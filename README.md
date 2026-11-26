# MARA: Medical Agentic Resident Assistant (Showcase)

> **This is a showcase repository for a design in progress.** MARA exists today as a published design, an interactive demo, and a Clinic preview inside MAX4 that uses invented patients only. It is not a deployed clinical product, and it does not hold FDA clearance or any certification.

MARA is MAX built for hospitals and clinics. It supports every role in an episode of care, from intake and scheduling through results, imaging, medications, billing and claims. It proposes labelled insights with sourced evidence and confidence. A clinician accepts, edits or rejects each one. Nothing is autonomous for medical decisions, prescriptions or claims.

**Try it:** [interactive demo](https://www.maxresearchcollective.com/demos/mara-demo.html) · [project page](https://www.maxresearchcollective.com/mara.html)

## Design principles

- **Labelled insights, never stated facts.** Each proposal shows its sources and confidence.
- **A person decides.** The method matches MAX4; only who may accept changes, from the user to a clinician.
- **Earned authority.** Each AI function moves up or down a ladder (Heard, Tried, Held, Trusted) based on measured outcomes, and is demoted when an outcome proves it wrong.
- **Talk to a person.** One tap hands the patient to a named nurse, with the transcript attached.
- **Audit.** The log names who allowed every AI action.
- **Cohort privacy.** Population insights are computed from 11 or more patients and shown only at 50 or more, with the count always visible.

## Standards in the design

FHIR, X12, CDS Hooks, TEFCA, DICOM and DICOMweb, plus HIPAA, PHI and audit requirements.

## Imaging prototype

A local Orthanc PACS and pydicom scripts exercised a DICOM workflow on synthetic studies: clinical context carried with an order, studies associated by accession number, and a signed read routed back to the encounter. De-identification was tested to find privacy gaps before any patient use. This is research, not a production imaging capability.

## Flow

```mermaid
flowchart LR
    D[Patient record<br/>FHIR, X12, DICOM] --> M[MARA]
    M --> P[Labelled insight<br/>evidence + confidence]
    P --> C{Clinician}
    C -->|accept| O[Action recorded]
    C -->|edit| O
    C -->|reject| O
    O --> A[Audit log:<br/>who allowed it]
    O --> G[Outcome grading<br/>raises or lowers authority]
```

## Screenshots

All screenshots use invented patients.

**Clinician view**

![Clinician view](docs/screenshots/clinician.png)

**Authority strip**

![Authority strip](docs/screenshots/authority.png)

**Nurse handoff**

![Nurse handoff](docs/screenshots/handoff.png)

**Audit log**

![Audit log](docs/screenshots/audit.png)

**Guided tour**

![Guided tour](docs/screenshots/guided-tour.png)

**Triage questions**

![Triage questions](docs/screenshots/triage-questions.png)

**Triage wizard**

![Triage wizard](docs/screenshots/triage-wizard.png)

**Coverage check**

![Coverage check](docs/screenshots/coverage.png)

**Learning loop**

![Learning loop](docs/screenshots/learning-loop.png)

## Read more

- MARA: A Medical Agentic Resident Assistant That Learns From Every Encounter and Never Makes the Decision (white paper, Sep 2026)
- MARA Demo Update: Earned Authority and a Person on Call (Oct 2026)
