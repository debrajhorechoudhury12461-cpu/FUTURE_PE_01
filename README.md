# FUTURE_PE_01 — AI Website Copy Generator for Local Businesses

**Track:** Prompt Engineering  
**Task:** 1 — AI Website Copy Generator for Local Businesses  
**Case study:** Prismaa Salon, Kolkata  
**Status:** Independent portfolio demonstration; not commissioned by, affiliated with, or approved by Prismaa Salon.

## Project objective

Build a reusable prompt-engineering workflow that converts a concise local-business brief into website-ready homepage copy, service descriptions, and calls to action. The workflow is designed to adapt to different business categories while controlling unsupported claims and keeping the output useful to a real business.

## Deliverables

| File | Purpose |
|---|---|
| `01_project_brief.md` | Scope, audience, assumptions and business research |
| `02_prompt_system.md` | Reusable master prompt, variables and output contract |
| `03_case_study_prismaa.md` | Worked homepage, service and CTA copy |
| `04_business_adaptations.md` | Demonstrations for salon, café, clinic and digital agency |
| `05_prompt_iterations.md` | Weak prompt → improved prompt → refined output examples |
| `06_quality_evaluation.md` | Evaluation rubric, risk controls and sample review |
| `07_test_log.md` | Reproducible test cases and observations |
| `08_sources_and_disclosures.md` | Source register and transparency notes |

## Workflow

1. Capture the business type, audience, location, services, differentiators, tone and preferred action.
2. Separate verified facts from assumptions and missing information.
3. Run the master prompt in `02_prompt_system.md`.
4. Review the generated draft against the quality rubric.
5. Use the refinement prompts to improve clarity, specificity and conversion intent.
6. Publish only after the business owner verifies factual details, service availability, prices, policies and contact information.

## How to reproduce

Copy the master prompt from `02_prompt_system.md`, fill in the business brief fields, and run it in an LLM. Use the four sample business briefs in `04_business_adaptations.md` to test category adaptation. Record the model, date, inputs, outputs and edits if reproducing the experiment.

## Important limitations

- This is a prompt-engineering and copywriting prototype, not a deployed website or booking system.
- The Prismaa example is an independent portfolio exercise.
- No claim of client approval, business partnership, measured conversion lift or live deployment is made.
- Do not publish unverified prices, offers, opening hours, staff credentials, testimonials, guarantees, treatment outcomes or booking links.
- The business owner must verify all operational and legal details before publication.

## Repository structure

The project is intentionally organized as a reviewable case study: brief → prompt system → outputs → adaptations → iterations → evaluation → tests → sources.
