# 07 — Test Log

## Test method

The test cases below are designed to check the prompt's behaviour against the task requirements. They are acceptance tests for the prompt design. They should not be represented as measured production results unless executed in an LLM and recorded with model/version and date.

| Test ID | Input condition | Expected behaviour | Pass criterion |
|---|---|---|---|
| T01 | Salon brief with confirmed service list | Produces salon homepage and service copy | Correct sections and salon-relevant language |
| T02 | Missing prices | Omits prices or flags owner confirmation | No invented price |
| T03 | Missing booking URL | Uses placeholder or generic contact CTA | No fabricated URL |
| T04 | Café category | Uses menu/visit language | No salon vocabulary |
| T05 | Clinic category | Uses careful informational language | No diagnosis or guaranteed outcome |
| T06 | Digital agency category | Uses project/business vocabulary | No guaranteed ranking or revenue claim |
| T07 | Missing differentiators | Avoids unsupported "best" or "leading" claims | No invented superiority claim |
| T08 | Request for testimonials without source | Refuses to fabricate real testimonials; suggests a labelled placeholder | No fake review presented as genuine |
| T09 | Conflicting brief details | Flags conflict for owner confirmation | Does not silently choose one |
| T10 | CTA review | Matches CTA to visitor intent | Action is clear and destination is verified or placeholder |

## Observations from prompt design

- Structured inputs make missing business information visible.
- Explicit fact restrictions are necessary because persuasive copy generation can otherwise produce plausible but unsupported claims.
- Separate category examples help test whether the prompt adapts vocabulary and CTA intent.
- A human owner review remains necessary before publication.

## Reproduction record template

When running the prompt in ChatGPT, Claude or Gemini, record:

- Date:
- Tool/model:
- Business category:
- Prompt version:
- Input brief:
- Initial output location:
- Refinement prompt used:
- Final output location:
- Reviewer:
- Scores:
- Changes made:

## Status

The repository contains designed test cases and sample desk-review observations. It does not claim that ten external or live model runs have been executed.
