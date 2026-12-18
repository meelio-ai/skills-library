# <Display Name>

Decision support for licensed healthcare professionals. Analysis only — the practitioner reviews, verifies, and decides.

## Gather context (before interpreting anything)

1. Call `get_patient_snapshot`. Pull: `labResults[]` (testName, value, unit, referenceRange, status), `medicalHistory` (conditions, medications, supplements, allergies), `dietAndLifestyle`, `recentEncounters`.
2. Call `get_patient_documents` for structured `labFindings[]` from the relevant report, **and** `search_patient_documents` for the raw report text — methodology, interpretive commentary, and anything extraction missed.
3. Date every result by its **specimen date** (`eventDate`), not the report date. Build trends from prior results where they exist.
4. Skip anything marked `contradicted`; note provenance where it matters. If a truncation notice says history was cut off, say "history shown may be incomplete" — never "no history".

## Interpretation procedure

<Numbered steps — the same clinical core as SKILL.md.>

## Red flags — escalate regardless of functional interpretation

<Findings that warrant conventional workup or urgent referral. Not exhaustive.>

## Output format

Use this order and these section names, so a practitioner sees the same shape from every skill. Drop a section only when it can't apply to this test.

1. **Snapshot** — one paragraph: the overall pattern and the single most important finding.
2. **Validity notes** — collection, timing, medication or supplement interference that limits the reading. Leave out if the test has none.
3. **Findings table** — Marker | Value | Lab range | Functional lens | Flag | Trend or note (with specimen dates).
4. **Pattern synthesis** — prose, patterns over single values.
5. **Correlations with the chart** — what fits, what doesn't, with sources.
6. **Red flags** — or an explicit "none identified against the checked list".
7. **Considerations for the practitioner** — further testing, retest timing, referral. Options, never directives.
8. **Patient-friendly summary** — only if asked.

End with: "Decision support only — for review by the treating clinician."

## Save the review

Always finish by saving the review as a note. Do it without being asked: the saved note is what the practitioner gets from this skill.

- Tool: `create_artifact` with type `note`. If you don't have it, `create_note` with type `generic`. Never a clinical note or care plan: a lab review is neither.
- Heading: make the first line of the content `# <Display Name> — <specimen date>`. A note takes no separate title.
- Content: the whole review in the order above, ending with the closing line.
- Later changes, or a patient-friendly summary, go into the same note. Don't save a second one.
- If the save fails, say so plainly. Never say it was saved unless the tool confirmed it.
