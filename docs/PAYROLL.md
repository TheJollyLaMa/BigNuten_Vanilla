# BigNuten Payroll

BigNuten tracks contributor rewards in `payroll-queue.json` and account totals in
`contributor-accounts.json`. The automation supports both ART and BNUT without
requiring a private key in GitHub Actions.

## Bounty Labels

An issue may have one bounty label for each currency:

- `bounty: 25 ART` or `bounty: 25 $ART`
- `bounty: 100 BNUT` or `bounty: 100 $BNUT`
- `test-bounty: 5 ART` or `test-bounty: 5 $ART`
- `test-bounty: 20 BNUT` or `test-bounty: 20 $BNUT`

Amounts must be positive decimals. Matching is exact and case-insensitive. One
ART and one BNUT label may coexist, producing one payout per currency. Two labels
for the same currency are ambiguous and stop processing so a maintainer can fix
the labels.

Every newly queued entry includes uppercase `currency: "ART"` or
`currency: "BNUT"`. Historical entries without `currency` remain valid and are
always interpreted as BNUT.

## Contributor Requests

The Contributor Request issue form asks only for a GitHub handle, payout wallet,
the technical work the contributor wants to help with, and relevant links. A
GitHub-native workflow assigns new `contributor-request` issues to the repository
owner, which creates a normal GitHub notification. Approved contributors are
added to `contributor-accounts.json` by a maintainer.

Account totals are initialized only when needed:

- `artPending` and `artEarned` track ART.
- `bnutPending` and `bnutEarned` track BNUT.
- `issuesClosed` and `ideasCredited` contain unique issue references.

Existing fields and values are never reset by the payroll scripts.

## Merge And Recovery Flow

The Bounty Bot runs when a pull request targeting `main` is merged. It discovers
issues from closing keywords, title references, and GitHub closing links, then:

1. Reads every supported bounty label on each issue.
2. Selects a whitelisted PR author or issue assignee.
3. Appends non-duplicate entries to `payroll-queue.json`.
4. Accrues the matching ART or BNUT account totals.
5. Posts a currency-specific confirmation with deterministic BigNuten artwork.

For a missed link or historical merge, manually run **Bounty Bot** with the PR
number and optional comma-separated issue numbers. Recovery uses the same code,
validation, deduplication, and account updates as the automatic path.

The deduplication identity is issue reference, contributor, role, and currency.
This permits ART and BNUT for the same participant and issue while preventing a
second payout in one currency. The implementer/idea-originator same-person safety
rule is also evaluated independently per currency.

## Idea Credit

Add the exact label `idea-credit: @github-user` to credit a whitelisted idea
originator. Each bounty currency is split separately:

- 80% to the implementer with role `implementer`.
- 20% to the originator with role `idea-originator`.

The issue is added once to both participants' `issuesClosed`; it is also added
once to the originator's `ideasCredited`.

## Testing Flow

Assign the testing issue to the intended whitelisted tester and add one or both
supported `test-bounty` labels.

1. The assigned tester comments `/test-complete`.
2. The repository owner reviews the work and comments `/test-approved`.
3. Every supported test-bounty currency is queued for the selected whitelisted
   tester with role `tester`.

When multiple assigned users have wallets, approval stops as ambiguous unless
the command author is one of those assigned testers. Remove extra assignees before
owner approval to select a single tester.

## Settlement

Run **Settle Payroll** with optional contributor, issue, and currency filters.
Leaving a filter blank selects all values. Settlement moves matching entries from
`pending` to `settled` and transfers their amount from the corresponding pending
account field to its earned field.

BNUT and USDC are settled through the shared `ArtFiSettlementRouter`, using the
repository fund configured in `settlement-router.json`. The router isolates fund
balances by asset, approves contributor wallets by GitHub identity hash, and
prevents duplicate work references on-chain. USDC amounts use six decimals;
legacy BNUT records use 18 on-chain decimals and eight ledger decimals.

BigNuten uses the already-deployed shared Base router at
`0x8ecca903e2a6Daa8CCbB933700e4F2C58C44A4B5`. Its project fund is
`bignuten-repo-dev`. ART, USDC, and the shared-router BNUT asset are configured
in `settlement-router.json`; each asset must be approved and funded on that
router before it can settle.

## Validation And Operations

Run the focused checks locally:

```sh
node --test test/payroll.test.js test/commentArt.test.js
node scripts/validatePayrollQueue.js
```

The validation workflow watches the queue, accounts, payroll scripts, tests, and
workflow definitions. It accepts legacy currency-less BNUT records and rejects
unsupported currency values, lowercase explicit currencies, invalid amounts,
wallet mismatches, and duplicate issue/contributor/role/currency entries.

All workflows use repository-local Node scripts and GitHub's REST/GraphQL APIs.
They require only the automatically provided `GITHUB_TOKEN`; there are no SMTP,
wallet private-key, or third-party action secrets.# BigNuten Payroll System

This document describes the complete payroll queue system introduced in v2.0.0 — how contributors get whitelisted, how bounties flow from issue to on-chain payout, and which scripts and workflows maintain the system.

---

## Table of Contents

1. [Overview](#overview)
2. [Contributor Registration](#contributor-registration)
3. [Payroll Queue Structure](#payroll-queue-structure)
4. [Idea → Bounty Credit Flow](#idea--bounty-credit-flow)
5. [Workflow Reference](#workflow-reference)
6. [Scripts Reference](#scripts-reference)
7. [Settle Cycle Step-by-Step](#settle-cycle-step-by-step)
8. [Audit & Verification](#audit--verification)

---

## Overview

The payroll system is the end-to-end pipeline for rewarding contributors with $BNUT:

```
Issue labelled           PR merged            Admin settles
"bounty: N BNUT"    ─►  payout queued    ─►  on-chain payout
     │                       │                     │
bounty-label.yml        bounty-bot.yml        Admin Panel
                       payroll-queue.json    BigNutenTreasury
                       contributor-accounts.json  ContractPaid event
```

**Key design principle:** No private keys in CI. All on-chain actions go through the admin's MetaMask wallet in the BigNuten app. GitHub Actions only handles off-chain bookkeeping (JSON files).

---

## Contributor Registration

Before any $BNUT payout can be processed, the contributor must be registered in the whitelist.

### Whitelist File

[`contributor-accounts.json`](../contributor-accounts.json) — the authoritative list of registered contributors.

```jsonc
{
  "_comment": "Whitelist of registered contributors. Wallet addresses added by maintainer only.",
  "contributors": [
    {
      "github": "octocat",                              // GitHub username
      "displayName": "Octocat",                         // Human-readable name
      "role": "contributor",                            // "owner" or "contributor"
      "walletAddress": "0xABC...",                      // Selected-network payout address (Base default, Optimism fallback)
      "bnutEarned": 0,                                  // Cumulative settled payouts
      "bnutPending": 0,                                 // Queued but not yet settled
      "issuesClosed": [],                               // Issue refs credited
      "registeredAt": "2026-03-20T00:00:00.000Z"       // Onboarding timestamp
    }
  ]
}
```

### Registration Process

1. Contributor expresses interest on a bounty issue or contacts `@TheJollyLaMa` directly.
2. Maintainer arranges a brief video call or direct conversation to verify identity and collect the preferred payout wallet address. Base is now the default BNUT network; Optimism remains the fallback if that is the active selection.
3. Maintainer opens **Admin Panel → Contributors Admin** in the BigNuten app:
   - Loads the current `contributor-accounts.json` from GitHub
   - Adds a new entry with the contributor's GitHub username, display name, and wallet address
   - Downloads the updated JSON
4. Maintainer commits the updated `contributor-accounts.json` to `main` (requires CODEOWNER review).
5. Contributor is assigned to the bounty issue — work can begin.

> ⚠️ Only the maintainer can add entries to `contributor-accounts.json`. Contributors must not open PRs to self-register.
>
> 🔗 A contributor the maintainer registered in any other Decent payroll repo is imported here automatically by **Sync Shared Contributors** (before each bounty run and every six hours). See [DecentBusking payroll docs](https://github.com/TheJollyLaMa/DecentBusking/blob/main/docs/PAYROLL.md#merge-and-recovery).

---

## Payroll Queue Structure

[`payroll-queue.json`](../payroll-queue.json) — the off-chain payout ledger.

### Schema

```jsonc
{
  "pending": [
    {
      "issueRef": "TheJollyLaMa/BigNuten_Vanilla#45",  // org/repo#issue_number
      "contributor": "0xABC...",                         // Selected-network payout address (Base default, Optimism fallback)
      "contributorGithub": "octocat",                    // GitHub username
      "amount": "500",                                   // BNUT (decimal amounts supported, not wei; e.g. "0.5", "500")
      "role": "implementer",                             // optional: "implementer" | "idea-originator"
      "queuedAt": "2026-03-20T12:00:00.000Z",           // ISO 8601 timestamp
      "queuedBy": "bounty-bot"                          // "bounty-bot" or maintainer username
    }
  ],
  "settled": [
    {
      "issueRef": "TheJollyLaMa/BigNuten_Vanilla#44",
      "contributor": "0xABC...",
      "contributorGithub": "octocat",
      "amount": "500",
      "role": "implementer",                             // optional
      "queuedAt": "2026-03-19T12:00:00.000Z",
      "queuedBy": "bounty-bot",
      "settledAt": "2026-03-19T18:00:00.000Z",          // When settled on-chain
      "settledBy": "TheJollyLaMa",                       // Who ran settle-payroll.yml
      "txHash": "0x..."                                  // Optional: on-chain tx hash
    }
  ]
}
```

### Validation Rules

Every push or PR touching `payroll-queue.json` triggers `validate-payroll-queue.yml`, which runs `scripts/validatePayrollQueue.js`. Entries are rejected if:

| Rule | Check |
|---|---|
| Required fields | `issueRef`, `contributor`, `contributorGithub`, `amount`, `queuedAt` must be present |
| `issueRef` format | Must match `org/repo#N` (e.g. `TheJollyLaMa/BigNuten_Vanilla#45`) |
| `contributor` format | Must be a valid Ethereum address (`0x` + 40 hex chars) |
| `amount` value | Must be a positive number (integers and decimals like `"0.5"` are both valid) |
| Duplicate prevention | No two entries may share the same `issueRef` + `contributor` + `role` combination |
| Whitelist membership | `contributorGithub` must match an entry in `contributor-accounts.json` |

> **Note:** The optional `role` field (`"implementer"` or `"idea-originator"`) is used for idea-credit payout splits (see [Idea → Bounty Credit Flow](#idea--bounty-credit-flow)). Entries without a `role` are treated as standard contributor payouts (backward-compatible with the pre-idea-credit queue format).

---

## Idea → Bounty Credit Flow

BigNuten recognises that brilliant ideas often come from community members who may not write the code. This flow ensures idea originators are rewarded alongside the implementer.

### Overview

```
Community member         Maintainer              PR merged
submits idea       ─►  marks idea-adopted   ─►  payout split
     │                  idea-label.yml           bounty-bot.yml
     │                       │                        │
  Discussion/Issue       idea-adopted label     80% → implementer
                       idea-credit: @user       20% → originator
```

### Step-by-Step

1. **Idea Submission** — A community member opens a Discussion or Issue with a clearly described feature idea.
2. **Validation** — Maintainers and community upvote, comment, and iterate.
3. **Adoption** — Maintainer runs **Actions → Idea Adopted Label → Run workflow**:
   - Inputs: `issue_number`, `idea_credit_username` (originator's GitHub handle), `major_feature` (boolean)
   - Creates and applies `idea-adopted` (purple) and `idea-credit: @<username>` (teal) labels to the issue.
   - Posts an adoption comment explaining the split.
4. **Implementation** — A contributor (may be a different person) is assigned and opens a PR closing the idea issue.
5. **Payout on Merge** — The Bounty Bot detects the `idea-credit` label and automatically queues:
   - **80% of the bounty** → PR implementer(s) (entry `role: "implementer"`)
   - **20% of the bounty** → idea originator (entry `role: "idea-originator"`)
6. **DNFT (optional)** — For major features, the maintainer opens **Payroll → 🎖️ Feature Originator DNFTs** in the BigNuten app and mints a "Feature Originator" DNFT to the originator's wallet.

### Payout Split Math

| Total Bounty | Originator (20%) | Implementer (80%) |
|---|---|---|
| 1 BNUT | 0.2 BNUT | 0.8 BNUT |
| 4 BNUT | 0.8 BNUT | 3.2 BNUT |
| 5 BNUT | 1 BNUT | 4 BNUT |
| 10 BNUT | 2 BNUT | 8 BNUT |

> Decimal amounts are supported end-to-end. The originator entry is always created when an `idea-credit` label is present and the originator amount is greater than zero (e.g. `0.2 BNUT` for a 1 BNUT bounty). `$BNUT` has 18 decimals (like ETH), so fractions are valid on-chain via `ethers.parseEther(amount)`. The table above shows per-implementer splits; when multiple implementers are present each receives the listed implementer share.

### contributor-accounts.json additions

Idea originators who receive credits will have an `ideasCredited` array added to their account entry:

```jsonc
{
  "github": "octocat",
  "bnutPending": 0.2,
  "ideasCredited": ["TheJollyLaMa/BigNuten_Vanilla#42"],  // issues where their idea was credited
  "issuesClosed": ["TheJollyLaMa/BigNuten_Vanilla#42"]    // also included here for unified ledger
}
```

---

## Workflow Reference

### [`bounty-label.yml`](../.github/workflows/bounty-label.yml)

**Trigger:** `workflow_dispatch` (manual)  
**Inputs:** `issue_number`, `amount_bnut`  
**Actions:**
1. Create label `bounty: <amount> BNUT` in the repo (gold, `#f0c040`) if it doesn't exist
2. Apply the label to the specified issue
3. Post an announcement comment: "🪙 This issue carries a bounty of N $BNUT!"

---

### [`idea-label.yml`](../.github/workflows/idea-label.yml)

**Trigger:** `workflow_dispatch` (manual)  
**Inputs:** `issue_number`, `idea_credit_username`, `major_feature` (true/false)  
**Actions:**
1. Create `idea-adopted` label (purple, `#7c3aed`) if it doesn't exist
2. Create `idea-credit: @<username>` label (teal, `#0891b2`) if it doesn't exist
3. Apply both labels to the issue
4. Post an adoption announcement comment crediting the originator and explaining the 80/20 split

> Run this after validating a community idea. On PR merge, `bounty-bot.yml` detects the `idea-credit` label and automatically splits the payout.

---

### [`bounty-bot.yml`](../.github/workflows/bounty-bot.yml)

**Trigger:** Issue assigned (`issues: [assigned]`) + PR merged (`pull_request: [closed]` where `merged == true`)  
**On issue assigned:**
1. Find the bounty label on the issue
2. Post a bounty announcement comment tagging the assignee

**On PR merged:**
1. Find referenced issues via three methods (in priority order):
   - Parse `Closes #N` / `Fixes #N` / `Resolves #N` keywords in the PR body
   - Scan the PR title for bare `#N` references (e.g. `Fix #211: description`)
   - Query GitHub's GraphQL `closingIssuesReferences` (catches sidebar-linked issues)
2. Look up the bounty label amount on each discovered issue
3. Check for an `idea-credit: @<username>` label on the issue
   - If found: split the bounty (20% to originator, 80% to implementer)
4. Look up each contributor's wallet in `contributor-accounts.json`
5. Append entries to `payroll-queue.json` (`pending[]`) — with `role` field when idea-credit is in effect
6. Increment `bnutPending` in `contributor-accounts.json`; add `ideasCredited` entry for the originator
7. Commit both files
8. Post a confirmation comment on the issue (includes split summary when applicable)

> ⚠️ **Best practice:** Always include `Closes #N` (or `Fixes #N` / `Resolves #N`) in the PR body.
> This is the most reliable trigger. Title references and GitHub-linked issues are secondary
> fallbacks. If all detection methods fail (e.g. the PR has no link to the issue at all), use
> `bounty-payout.yml` for manual remediation.

---

### [`bounty-payout.yml`](../.github/workflows/bounty-payout.yml)

**Trigger:** `workflow_dispatch` (manual — fallback)  
**Inputs:** `issue_number`, `contributor_github`, `amount_bnut`  
**Actions:**
1. Log payout details
2. Append a manually-specified entry to `payroll-queue.json` (`pending[]`)
3. Deduplicate pending entries
4. Commit the file
5. Post a comment on the issue

> Use this when the Bounty Bot did not auto-queue (e.g. PR was merged without any issue
> reference, or the assignee was not yet whitelisted at the time of merge). Entries added this
> way use `"queuedBy": "manual-remediation"` to distinguish them from auto-queued entries.

---

### [`testing-bounty.yml`](../.github/workflows/testing-bounty.yml)

**Trigger:** Issue assigned (`issues: [assigned]`) + issue comment created (`issue_comment: [created]`)  
**Label:** `test-bounty: <amount> BNUT` (cyan/teal — distinct from standard bounty labels)  
**Flow:**

1. **Issue assigned** — announces the test bounty to the assigned tester (same personalized/onboarding comment style as `bounty-bot.yml`)
2. **Tester comments `/test-complete`** — verifies commenter is actually assigned, then posts a review-request comment tagging `@TheJollyLaMa`
3. **Admin comments `/test-approved`** — only `@TheJollyLaMa` may use this command; queues a payout entry with `role: tester` in `payroll-queue.json`, increments `bnutPending` in `contributor-accounts.json`, and posts a confirmation comment

> **Privacy:** No wallet addresses are ever posted in comments. Wallets are looked up privately from `contributor-accounts.json`.

> **Deduplication:** Duplicate `tester` entries for the same issue + contributor are skipped.

> **Admin solo flow:** Initially `@TheJollyLaMa` is both the tester and the approving admin, so they assign themselves, complete the test work, comment `/test-complete`, then comment `/test-approved`.

---

### [`settle-payroll.yml`](../.github/workflows/settle-payroll.yml)

**Trigger:** `workflow_dispatch` (manual)  
**Inputs:** `issue_refs` (comma-separated), `tx_hash` (optional), `settled_by`  
**Actions:**
1. Parse the list of `issueRef` values to settle
2. Move matching entries from `pending[]` to `settled[]`
3. Add `settledAt`, `settledBy`, and optionally `txHash` to each settled entry
4. Commit the updated `payroll-queue.json`
5. Post a settlement comment on each settled issue

---

### [`validate-payroll-queue.yml`](../.github/workflows/validate-payroll-queue.yml)

**Trigger:** Push or PR touching `payroll-queue.json` or `contributor-accounts.json`  
**Actions:**
1. Run `node scripts/validatePayrollQueue.js`
2. Fail the check if any validation rule is violated
3. Block the merge if run on a PR

---

### [`setup-branch-protection.yml`](../.github/workflows/setup-branch-protection.yml)

**Trigger:** `workflow_dispatch` (manual)  
**Actions:**
1. Apply branch protection rules to `main`:
   - 1 approving review required from CODEOWNER
   - Stale reviews dismissed on new commits
   - Force pushes blocked
   - `validate-payroll-queue` check must pass

---

## Scripts Reference

### [`scripts/validatePayrollQueue.js`](../scripts/validatePayrollQueue.js)

Node.js script that validates `payroll-queue.json` structure and entries. Called by `validate-payroll-queue.yml`.

**Exit codes:**
- `0` — all entries valid
- `1` — one or more validation errors (details printed to stdout)

**Usage:**
```bash
node scripts/validatePayrollQueue.js
```

---

### [`scripts/payContributor.js`](../scripts/payContributor.js)

Hardhat script to pay a single contributor via the BigNutenTreasury contract directly from the CLI. Intended as a fallback / emergency tool.

**Usage:**
```bash
CONTRIBUTOR_ADDRESS=0x... ISSUE_REF=TheJollyLaMa/BigNuten_Vanilla#45 AMOUNT=500 \
  npx hardhat run scripts/payContributor.js --network optimism
```

---

### [`scripts/deploy.js`](../scripts/deploy.js)

Hardhat deployment script for all BigNuten contracts. See [`docs/DEPLOYMENTS.md`](DEPLOYMENTS.md) for deployed addresses.

---

## Settle Cycle Step-by-Step

A complete walk-through of settling a batch of payouts:

### Prerequisites
- Pending entries exist in `payroll-queue.json`
- Treasury has sufficient $BNUT balance (check Admin Panel → Treasury Admin)
- Owner wallet connected to MetaMask on Base Mainnet; legacy Optimism payouts are historical records

### Steps

**1. Open the BigNuten app**
```
https://thejollylama.github.io/BigNuten_Vanilla/
```

**2. Connect MetaMask**
- Click the wallet button (top right)
- Select the owner wallet on the active payout network
- The Admin Panel appears in the ⚕︎ staff dropdown

**3. Check Treasury Balance**
- Admin Panel → Treasury Admin → view current BNUT balance
- If low: Admin Panel → $BNUT Admin → Quick Mint (with Mint-to-Treasury checked)

**4. Settle Payroll**
- Admin Panel → Payroll → load pending entries
- Review the list of pending payouts
- Click **Settle All Pending**
- MetaMask prompts: confirm the `batchPayContributors()` transaction
- Wait for the Base transaction confirmation
- Copy the transaction hash

**5. Commit the Settlement**
- Go to GitHub → Actions → Settle Payroll → Run workflow
- Enter the `issueRef` values settled (comma-separated)
- Paste the transaction hash (optional but recommended)
- Click **Run workflow**
- The workflow moves entries from `pending[]` to `settled[]` in `payroll-queue.json`

**6. Verify On-Chain**
- Visit the Base BigNutenTreasury contract on BaseScan
- Check **Events** tab for `ContributorPaid(contributor, issueRef, amount)` events
- Verify each contributor received the correct amount

---

## Audit & Verification

### Off-Chain Audit

`payroll-queue.json` is a complete, append-only ledger. The `settled[]` array is the permanent record of every payout ever processed. Each entry includes:
- Who was paid (`contributor` + `contributorGithub`)
- For what work (`issueRef`)
- How much (`amount`)
- When it was queued and settled
- Who settled it
- Optional on-chain proof (`txHash`)

### On-Chain Audit

Every payout through `batchPayContributors()` emits:

```
ContributorPaid(address contributor, string issueRef, uint256 amount)
```

Query new payout events on the deployed Base treasury. Older payouts remain on the legacy Optimism treasury:
```
https://basescan.org/address/0x9aC977ED07953B97575CdE424C9bb67b53D9D09E#events
```

Or use the view helpers on the contract:
- `getTotalPaid(address)` — cumulative BNUT paid to a contributor
- `isIssuePaid(string)` — whether an issue ref has already been settled (double-pay guard)

### Double-Pay Guard

`BigNutenTreasury.sol` maintains an `issuePaid[issueRef]` mapping. Once an issue ref has been paid, any subsequent call for the same ref will **revert**. This is enforced at the contract level and is independent of the off-chain queue state.

---

*Last updated: 2026-03-24 — reflects v2.1.0 (decimal BNUT payout support).*
