# Contributor registry: consent and verification proposal

Status: proposed for [issue 23](https://github.com/WhyDRS/.github/issues/23). This is a design for review, not an approved registry, collection process, or policy for membership, tokens, votes, or rewards.

## What the registry would prove

A binding would say only that someone controlled a platform account and a particular public wallet key when they verified the binding. It would not prove their legal identity, that two accounts represent distinct people, or eligibility for anything. Anyone can contribute without providing a wallet or agreeing to publication.

Linking even public handles and wallet keys creates new information: it can expose relationships across communities and reveal a wallet's public transaction history. Do not scrape, enrich, bulk import, or join identities from issue activity, chat logs, or ledger history. Do not build a public export by default.

## Proposed record lifecycle

1. **Request.** The contributor initiates the link for one platform account and one key. Store an opaque record ID, the platform's stable account ID where available, and the supplied public key only in a restricted verification store. Never ask for a seed, secret key, transaction, or fund transfer.
2. **Verify control separately.** Use a provider-supported authenticated check for the stable account ID, without persisting the provider token. Verify a signed, non-transaction challenge for the public key with a reviewed wallet verification standard. Bind the challenge to the operator's origin, the specific linking purpose and record, a fresh random nonce, and an expiry. Fail if either proof is absent, expired, mismatched, or already used. A successful verification does not publish anything.
3. **Ask before sharing.** If governance approves a particular viewer and purpose, show the contributor the exact proposed fields, audience, retention window, and consequences before asking for an affirmative choice. Link and sharing permissions are separate; sharing one handle does not authorize revealing other handles or any future integration. A deployment must not infer consent from a contribution or from public profile visibility.
4. **Withdraw or dispute.** Stop reads and new disclosures immediately when a binding is revoked, expired, or disputed. Do not silently transfer a claim when a handle is renamed or recycled. Require fresh proofs and fresh consent to replace a key or restore a link. Define an authenticated withdrawal path that does not depend solely on the old key, with independent proof and human escalation if account access is lost.

Keep a separate disclosure decision for each approved purpose. Require authentication and purpose-based access for any resolver; a caller without valid scope receives no record. Do not publish proofs, challenge material, internal account IDs, or change history. Keep short-lived verification evidence and a minimal restricted audit trail only for an approved retention period; set deletion and backup expiry rules before accepting records. Even if publication is later approved, explain that copies already made by others may be impossible to retract.

## Synthetic acceptance cases

| Input or event | Expected result |
| --- | --- |
| Synthetic account `example-contributor-a` proves control of synthetic key `fixture-key-1`, but does not consent to disclosure | Verified privately; ordinary lookups and exports return no binding |
| A verification challenge for another record, origin, or purpose is re-used | No binding is created or modified |
| The same display handle is presented with a different stable account ID | Treat it as a new claim, not the existing contributor |
| A verified contributor permits one integration to see only its chosen field | Other integrations and fields remain inaccessible |
| The synthetic contributor revokes or disputes the claim | Reject subsequent reads; reconcile caches and expire stored evidence according to the approved plan |

## Decisions required before implementation

Designate an accountable operator and dispute reviewer. Approve the verification method, authorized audience, disclosure goals, retention and revocation timelines, security review, and incident response. Decide separately whether public disclosure is necessary at all; any public listing would require a new explicit approval and contributor choice. Hosting, governance eligibility, token assignment, and participation rules remain undecided. This proposal does not authorize deployment or collection.
