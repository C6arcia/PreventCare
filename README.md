# PreventCare

PreventCare is a clinician-facing SMART on FHIR prototype for primary care. It helps a clinician review age- and history-based prevention prompts for the one patient currently open in an EHR, inspect selected chart records, and prepare a single editable note draft.

The meaningful feature beyond the starter app is the prevention review workflow: a prioritized record view, separate lines for dated records, limited age/history screening cues, per-reading blood pressure ranges, and clinician review/defer actions. It does not diagnose or write to the patient chart.

## Who it is for and what it does

PreventCare is for primary care clinicians reviewing preventive care with one patient at a time. It helps surface records and possible next steps that are easy to miss when the clinician must search several parts of the chart.

The clinician can:

- Review patient demographics and active conditions.
- Inspect abnormal-coded observations, blood pressure readings, screening history, and immunization history.
- See limited prompts for colorectal screening, mammography eligibility, and diabetes screening.
- Mark an item “Reviewed with patient” or “Deferred by patient,” with an optional reason and follow-up date.
- Build and edit one note draft, then copy it for clinician review and manual entry in the EHR.

## Try the app with synthetic data

The supported demo sandbox is the SMART Health IT R4 App Launcher. Use synthetic patients only.

1. Open the [SMART Health IT App Launcher](https://launch.smarthealthit.org/).
2. Choose **Provider EHR Launch** and **FHIR R4**.
3. Select a synthetic patient and provider.
4. Set the app launch URL to [https://c6arcia.github.io/PreventCare/launch.html](https://c6arcia.github.io/PreventCare/launch.html).
5. Launch the app and complete the sandbox authorization.

Launch PreventCare from the sandbox each time. Opening or refreshing the Pages dashboard directly does not provide a SMART authorization state; the app needs the EHR launch context.

## SMART on FHIR workflow and settings

### Launch type and context

PreventCare uses **EHR launch** (Provider EHR Launch), not standalone launch. The SMART simulator opens `launch.html` with an `iss` parameter identifying the selected FHIR server and an opaque `launch` parameter identifying the EHR launch session. The patient is selected in the simulated EHR. The app gets the patient context after authorization from `client.patient.id`; it does not hard-code a patient ID.

### FHIR server base URL (`iss`) and discovery

The app connects to the SMART Health IT **FHIR R4** simulator. The base URL is supplied dynamically as `iss` at launch, so there is no single simulator URL hard-coded in the app. In a recording, show the actual `iss` value in the launch URL (synthetic sandbox only).

In `launch.html`, fhirclient receives the issuer and discovers the authorization and token endpoints from the server’s SMART configuration at the well-known SMART configuration location. The browser is then sent to the authorization endpoint.

### Client ID

`my_web_app` is the public test client ID configured for the sandbox app. It identifies the application in the authorization request. It is not a client secret and is not an access token. A production EHR deployment would require registering the app and using the client ID issued for that registration.

### Scopes

`launch.html` requests:

- `launch`: requests the EHR launch context.
- `openid` and `fhirUser`: request the authenticated user’s identity context. The current dashboard does not display the clinician identity.
- `patient/Patient.read`: read the selected patient’s demographics and deceased indicator.
- `patient/Condition.read`: read conditions used for context such as a recorded hypertension or colorectal-risk history.
- `patient/Observation.read`: read results and measurements, including abnormal interpretations, blood pressure, BMI, and possible screening labs.
- `patient/Immunization.read`: read vaccine history.
- `patient/Procedure.read`: read procedures such as colonoscopy or mammography history.
- `patient/Encounter.read`: read encounter history that may contain screening context.

These are read-only patient scopes. The authorization server may grant fewer scopes than requested, and individual FHIR requests may fail. The app then shows a partial-data notice and prompts chart review rather than treating missing information as proof that care was not provided.

### Redirect URI

The app sets `redirectUri: "index.html"` in `launch.html`. fhirclient resolves this relative URI to the dashboard page under the current GitHub Pages site: `https://c6arcia.github.io/PreventCare/index.html`. The redirect URI in a production app registration must exactly match the URI used by the app.

### Starting and completing authorization

- **Start — `FHIR.oauth2.authorize()` in `launch.html`:** the SDK reads the EHR-supplied `iss` and `launch`, discovers the SMART authorization endpoint, and redirects the browser to it. The clinician authorizes access in the sandbox.
- **Return and token — `FHIR.oauth2.ready()` in `index.html`:** after authorization, the server returns the browser to the redirect URI with the authorization response. fhirclient validates the response, completes the authorization-code/access-token exchange at the token endpoint, and prepares the authorized client. Because this is a public browser app, no client secret is embedded in the repository.
- **FHIR reads:** only after `ready()` resolves does the dashboard use the authorized client to read the selected patient and search that patient’s resources.

The SDK performs the protocol details, but the flow is: EHR launch URL → authorization redirect → authorization response at `index.html` → SDK token handling → authorized FHIR requests using the patient context.

## FHIR resources and how the app uses them

In `index.html`, `client.patient.id` supplies the selected patient ID. The app reads that patient with `client.patient.read()` and searches the same patient’s records:

| FHIR resource | Request in the app | How PreventCare uses it |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, age from birth date, recorded gender, and deceased flag when explicitly present. |
| Condition | `Condition?patient={patientId}` | Recorded diagnoses and context; for example, whether hypertension or colorectal-risk terms are present. |
| Observation | `Observation?patient={patientId}&_sort=-date` | Abnormal-coded results, blood pressure, BMI, and possible screening-related labs. |
| Immunization | `Immunization?patient={patientId}` | Vaccine history and the limited Shingrix prompt for adults 50 and older. |
| Procedure | `Procedure?subject=Patient/{patientId}` | Possible completed screening procedures and their dates/statuses. |
| Encounter | `Encounter?patient={patientId}` | Additional screening-history context; an encounter alone is not treated as proof of a completed screening test. |

FHIR search responses are Bundles. The app extracts `entry[].resource` records, sorts dated items newest first, and uses them in the corresponding cards. Searches request up to 100 records per resource type; the app does not currently fetch later result pages.

## How the app presents records and handles missing information

- Observation values are shown to two decimal places where numeric; the exact source values remain available in expanded result details.
- Blood pressure components are categorized only when a complete systolic/diastolic pair and supported mm Hg units are available. Each range is a review cue for an individual reading, not a diagnosis; the app does not average readings across dates or know the measurement setting.
- Colorectal screening prompts use age and a limited set of recognizable completed test names and intervals. Ages 76–85 receive an individualized review prompt.
- Mammography prompts appear for ages 40–74. The clinician must confirm anatomy, eligibility, prior surgery, risk, results, and whether a record was screening or diagnostic.
- Diabetes screening prompts appear for ages 35–70 and consider a recorded BMI and A1C/glucose history. Missing BMI or condition data prompts chart review. A matching test within three years is only a timing cue; the clinician must review the result and indication.
- A missing or unavailable record is not treated as “not done.” If a search fails, the app shows partial data or an incomplete-history prompt. Recognized abnormal or positive results are presented for follow-up review, not as diagnoses or orders.
- The Shingrix card is a limited history prompt for adults 50 and older. No matching record means “confirm history,” not “unvaccinated” or definitively due.

## Visit note, privacy, and responsible development

Review choices and note details remain in the browser page. The note builder creates one editable draft for the clinician to review and copy. PreventCare does **not** create or update a FHIR note, write review statuses to the chart, or send messages to a provider’s office.

The app is intended for synthetic patient data from the SMART Health IT sandbox. The repository contains the sandbox’s public client ID, not a password or client secret. Access tokens and authorization codes are handled at runtime by fhirclient in the browser; do not paste tokens, authorization codes, passwords, real patient data, or secrets into source files, commits, screenshots, or submitted materials.

## Limitations

- The screening prompts cover a few common examples, not every recommended screening or a complete validated guideline engine.
- Eligibility depends on factors the app may not have, including anatomy, family history, symptoms, risk, prior surgery, pregnancy, outside records, and diagnostic versus screening intent.
- Matching relies partly on codes and display-text keywords; some records may not be recognized. The app does not reliably interpret every abnormal result or follow-up plan.
- The app does not write to the EHR. Clinicians must verify the chart and manually enter any note they choose to use.
- Query results are limited to the first 100 resources returned per type.
- Review choices and note drafts are not persisted to a server or patient chart.

## Kill the Clipboard

Not applicable. PreventCare is clinician-facing and does not create a patient sharing link, QR code, or patient summary for transfer.

## Recording guide

See [DEMO_GUIDE.md](DEMO_GUIDE.md) for a suggested walkthrough aligned to the assignment criteria, including what to show in the actual code.
