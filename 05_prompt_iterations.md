# 05 — Prompt Iteration and Improvement Log

## Example 1: From vague to structured

### Initial weak prompt

```text
Write a nice website for a salon. Make it attractive and get customers.
```

### Why it is weak

- No business name, location or audience.
- No confirmed service list.
- "Nice" and "attractive" are subjective.
- No output structure or CTA destination.
- No restrictions against invented prices, offers or claims.

### Improved prompt

```text
Write homepage copy for [Business Name], a salon serving [confirmed area].
The intended audience is [audience]. Use a warm, polished and welcoming tone.
Use only these confirmed services: [service list].
Create a hero headline, subheadline, short introduction, service overview and
appointment-enquiry CTA. Do not invent prices, discounts, opening hours,
staff credentials, reviews, guarantees or booking links. Mark missing facts
as [owner to confirm].
```

### Refinement prompt

```text
Review the draft for generic language. Make the value proposition clearer
and the CTA more specific. Keep every factual statement within the supplied
brief. Remove unsupported claims.
```

### Example output

**Headline:** Make time for a little care.  
**Subheadline:** Explore the services available at [Business Name] and contact the team to plan your visit.  
**CTA:** Enquire about an appointment.

## Example 2: From generic service text to useful service copy

### Weak prompt

```text
Write a description for a facial service.
```

### Improved prompt

```text
Write a website description for [exact service name] offered by [business].
Use only the service details below: [owner-approved description].
Explain what the service includes and what a visitor should confirm before
booking. Do not claim a medical, cosmetic or guaranteed result. If duration,
price, suitability or preparation is not supplied, do not guess.
Finish with a clear enquiry CTA.
```

### Why the improved prompt is better

It requires a confirmed service name and description, defines the audience-facing purpose, and prevents the model from inventing outcomes or practical details.

## Example 3: CTA refinement

### Weak CTA

"Click here."

### Improved CTA options

- Enquire about an appointment
- Ask about this service
- Contact the salon
- Explore available services

### Selection logic

Use an appointment CTA when the visitor is ready to act; use an enquiry CTA when important service details still need confirmation; use an exploration CTA for lower-intent visitors.

## Iteration protocol

For each real run:
1. Save the exact input brief.
2. Save the initial model output.
3. Identify factual gaps and generic phrases.
4. Run one targeted refinement prompt.
5. Save the revised output.
6. Record the reason for accepting or rejecting each material change.

Do not describe an example as an actual model experiment unless it has been run and the model, date and output have been recorded. The examples above are prompt-design demonstrations.
