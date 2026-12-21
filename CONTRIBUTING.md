# Contributing to ARA 2924 · Home Guardian · Furniture

Thanks for helping make homes safer around furniture. ARA 2924 is a local-first, trilingual (EN/PT/ES) home guardian: anchoring tall pieces, stability checks, glass and edge safety, cables and heat, moisture and seasonal inspections — without accounts, tracking or uploads of anyone's home.

## Principles

- **Local-first, always.** Inspection notes, photos and home layouts stay on the user's device. Contributions must not add analytics, remote fonts, trackers or network calls.
- **Safety without alarmism.** Advice should be calm, concrete and proportionate. General guidance never replaces qualified professionals for structural fixings, electrical work, gas appliances or extensive mould remediation — say so where relevant.
- **Accessibility.** Checklists must work with screen readers, keyboard navigation and large text; never encode risk by colour alone.
- **Use what people have.** Prefer straps, shims, corner protectors and rearrangement over buying new furniture.

## i18n parity (EN/PT/ES)

Every user-facing string and every guide section exists in English, Portuguese (pt-BR) and Spanish. When you add or change text:

1. Update all three languages in the same change — no language may lag behind.
2. Keep headings, list order and meaning parallel across `docs/guide.md` sections and the three READMEs.
3. Scenario summaries in `examples/scenarios.md` need PT and ES versions for every English scenario.

## Running the tests

```bash
node tests/run.mjs
```

The suite checks that the page, READMEs, guide and scenarios stay consistent and trilingual. Run it before opening a pull request; CI runs the same command on every push and pull request.

## Making a change

1. Keep changes small and focused; one topic per pull request.
2. Update `docs/guide.md`, `examples/scenarios.md` and `CHANGELOG.md` when behaviour or advice changes.
3. Never commit personal data: no real addresses, home photos, serial numbers or inspection records — use invented examples.
4. Describe the furniture risk your change addresses and how you verified the advice.

## Reporting a safety concern

If you spot advice that could make a home less safe — wrong anchoring guidance, unsafe heater clearances, risky cable routing — open an issue describing the piece, the situation and the safer alternative. Safety corrections take priority over new features.
