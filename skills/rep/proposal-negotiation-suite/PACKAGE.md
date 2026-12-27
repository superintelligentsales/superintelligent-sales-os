# Proposal & Negotiation Suite

Takes a deal from the group's decision to agreed terms.

## Skills in this suite

| Skill | Purpose | Status |
|---|---|---|
| proposal-generator | Turn what the buyer agreed to into a proposal, and plan the meeting where the seller presents it. | Built |
| negotiation-prep | Plan what to give, what to ask for in return, and where to walk away. | Planned |
| contract-redline-analysis | Compare the buyer's contract edits with the standard agreement. | Planned |
| verbal-to-contract-sequencing | List the steps from a verbal yes to a signed contract. | Planned |

## Before, during and after

- **Before:** check that the buyer has agreed on the objectives, the measure, the value and the outline of the work.
- **During:** present the proposal in a meeting and ask for the business.
- **After:** send the final version, with every change agreed in the meeting.

## What to set up first

Run `customization-onboarding`. This suite reads these fields in `/context/user-context.yaml`:

- `company.products`, `company.value_propositions`, `company.case_study_library_path`
- `financial.pricing_model`, `financial.standard_proposal_template_path`, `financial.discount_authority_levels`, `financial.concession_policy_path`, `financial.standard_contract_path`, `financial.legal_review_process`
- `voice.tone`, `voice.voice_filter_skill`

## Methodology

- [Proposal method](../../../docs/reference/methodology/proposal-method.md)
