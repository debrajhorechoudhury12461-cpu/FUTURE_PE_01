# 04 — Business Category Adaptation Tests

This file tests whether the same prompt system can adapt to four local-business categories. These are illustrative briefs, not claims about real businesses.

## Test A — Salon

**Input brief**
- Business name: `[Salon Name]`
- Category: Salon
- Audience: People looking for salon services in the local area
- Confirmed services: `[Owner-supplied service list]`
- Tone: Warm, polished, welcoming
- Primary action: Appointment enquiry

**Sample hero**
**A little time for yourself.**  
Explore the salon services available and contact the team to find an option that suits your plans.

**CTA:** Enquire about an appointment

**Category-fit note:** Emphasises service discovery and appointment planning. It does not promise beauty, hair or treatment outcomes.

## Test B — Café

**Input brief**
- Business name: `[Café Name]`
- Category: Café
- Audience: Nearby residents, students and people meeting locally
- Confirmed menu: `[Owner-supplied menu]`
- Tone: Relaxed, friendly, inviting
- Primary action: View menu / get directions

**Sample hero**
**Your next coffee break starts here.**  
Take a look at the menu, explore what is available and plan a visit to `[Café Name]`.

**CTA:** Explore the menu

**Category-fit note:** Uses café-relevant language and menu discovery. Do not claim speciality beans, dietary options, Wi-Fi, seating, delivery or opening hours unless verified.

## Test C — Clinic

**Input brief**
- Business name: `[Clinic Name]`
- Category: Healthcare clinic
- Audience: People seeking information about available clinical services
- Confirmed services: `[Clinician-approved service list]`
- Tone: Clear, calm, respectful
- Primary action: Contact clinic / request appointment

**Sample hero**
**Clear information for your next healthcare step.**  
Learn about the services offered by `[Clinic Name]` and contact the clinic to confirm appointment information.

**CTA:** Contact the clinic

**Category-fit note:** Prioritises clarity and avoids diagnosis, guaranteed outcomes, superiority claims or advice that should come from a qualified clinician. All medical claims require clinical and regulatory review.

## Test D — Digital agency

**Input brief**
- Business name: `[Agency Name]`
- Category: Digital agency
- Audience: Small and growing businesses evaluating digital support
- Confirmed services: `[Owner-supplied services]`
- Tone: Strategic, direct, professional
- Primary action: Project enquiry

**Sample hero**
**Make your next digital project more focused.**  
Explore the services offered by `[Agency Name]` and start a conversation about your business goals.

**CTA:** Discuss a project

**Category-fit note:** Uses project and business language. Do not promise rankings, revenue, lead volume, delivery timelines or client results without evidence.

## Cross-category adaptation check

| Category | Vocabulary focus | Primary CTA | Main risk to avoid |
|---|---|---|---|
| Salon | Services, visit, appointment | Enquire about an appointment | Unsupported treatment/result claims |
| Café | Menu, coffee, visit | Explore the menu | Invented menu, amenities or hours |
| Clinic | Services, appointment, information | Contact the clinic | Medical claims and outcome guarantees |
| Digital agency | Project, goals, services | Discuss a project | Guaranteed rankings or business results |

## Result

The prompt architecture can produce category-relevant headlines and CTAs when the category, audience, confirmed offer and tone are supplied. The examples are controlled demonstrations, not measured user or customer outcomes.
