# PreventCare demo and recording guide

This guide gives a simple walkthrough for demonstrating the app and explaining the code. The app is a prototype, so describe its screening outputs as clinician review cues, not diagnoses or orders.

## Before recording

1. Use only a synthetic SMART Health IT patient.
2. Launch PreventCare through the SMART Health IT App Launcher. Do not open the Pages dashboard directly.
3. In the sandbox, choose **Provider EHR Launch** and **FHIR R4**. Use:
   `https://c6arcia.github.io/PreventCare/launch.html`
4. Have the patient chart and the repository open so you can show the dashboard and code.
5. Keep authorization codes, `state` values, access tokens, passwords, and real patient information out of the recording. You can show the launch URL’s parameter names while obscuring their values.

## Suggested recording walkthrough

### 1. Explain the app’s purpose

Say that PreventCare is for primary care clinicians reviewing preventive care for one patient in the EHR. It helps bring patient context, abnormal observations, screening history, and immunization history into a focused review workflow.

Show the dashboard and explain what the clinician can do:

- See the selected patient’s name, age, recorded gender, and an explicit deceased indicator if the FHIR Patient record contains one.
- Review observation results and age/history-based screening or vaccine prompts.
- See each dated test, procedure, or immunization on its own line.
- Mark an item Reviewed with patient or Deferred by patient, with optional reason and follow-up date.
- Build and edit one note draft, then copy it for clinician review.

Explain what was added beyond the starter app: the starter’s selected-observation view became a clinician-focused patient review dashboard with record history, limited screening cues, prioritization, review/defer actions, and a single note draft.

### 2. Show the sandbox and synthetic patient

Show the SMART Health IT launcher, select **Provider EHR Launch** and **FHIR R4**, then select a synthetic patient and provider. Enter the launch page URL listed above.

Identify the sandbox as the SMART Health IT R4 simulator. The FHIR server base URL is not hard-coded: the simulator supplies it as the `iss` parameter to `launch.html`. In the recording, show the actual `iss` parameter name and obscure the rest of the URL if needed.

### 3. Explain the SMART launch and authorization code flow

Open `launch.html` and show these elements:

- The page checks for `iss` and `launch`; without them, it tells the user to start from the sandbox.
- `FHIR.oauth2.authorize()` starts authorization.
- `clientId: "my_web_app"` identifies this public test app. It is not a client secret or an access token.
- `scope` requests the launch context, user identity context, and read access to the patient resources used by the app.
- `redirectUri: "index.html"` sends the browser back to the dashboard under this GitHub Pages site.

Explain the sequence in your own words: the SMART sandbox opens `launch.html` with `iss` and `launch`; fhirclient uses the issuer to discover the authorization and token endpoints from SMART configuration; the browser goes to the authorization server; after clinician authorization, the authorization server redirects back with an authorization response. The public app uses the authorization-code flow, and fhirclient performs the token handling. The app does not embed a client secret.

The redirect URI must match the configured app URL. For this repository, the relative URI resolves to:

`https://c6arcia.github.io/PreventCare/index.html`

### 4. Explain the requested scopes

Show the scope array in `launch.html` and describe each group:

| Scope | Why it is requested |
| --- | --- |
| `launch` | Requests the EHR launch context. The EHR launch supplies the selected patient context. |
| `openid`, `fhirUser` | Request identity context for the authenticated user. The current dashboard does not display the clinician identity. |
| `patient/Patient.read` | Reads demographics and the deceased indicator for the selected patient. |
| `patient/Condition.read` | Reads recorded diagnoses and context used by review prompts. |
| `patient/Observation.read` | Reads test results, blood pressure, BMI, and other measurements. |
| `patient/Immunization.read` | Reads immunization history. |
| `patient/Procedure.read` | Reads procedure history such as colonoscopy or mammography. |
| `patient/Encounter.read` | Reads encounter history that may contain screening context. |

These are read scopes; the app does not request permission to write clinical data. The server may grant fewer scopes than requested or reject a request. When queries fail, the app reports partial data or asks the clinician to check the chart. Missing data is not treated as proof that a service was missed.

### 5. Explain authorization completion and patient-specific FHIR requests

Open `index.html` and show `FHIR.oauth2.ready()`. Explain that it handles the browser’s return from authorization and prepares the authorized client after the token exchange. The app then checks `client.patient.id`, reads the selected patient with `client.patient.read()`, and uses that same patient ID in FHIR searches.

Show `searchForPatient()` and the request list. The app requests:

- `Condition?patient={patientId}`
- `Observation?patient={patientId}&_sort=-date`
- `Immunization?patient={patientId}`
- `Procedure?subject=Patient/{patientId}`
- `Encounter?patient={patientId}`

The patient reference ties each response to the patient selected in the EHR launch. The app extracts each search Bundle’s `entry[].resource` records. It requests up to 100 records per resource type and does not currently follow additional pages.

Use these code locations in `index.html`:

- `FHIR.oauth2.ready()`: completes the SMART return and starts patient data loading.
- `searchForPatient()`: builds patient-specific FHIR searches and handles query failures.
- `renderPatient()`: presents demographic and condition context.
- `buildCards()`: creates the result, screening, and blood pressure review cues.
- `findScreeningEvidence()` and `screeningReviewState()`: match possible screening records and decide which history prompt to show.
- `buildVaccineCard()`: builds the immunization history and limited Shingrix prompt.
- `bloodPressureParts()` and `bloodPressureCategory()`: parse paired measurements and assign per-reading adult ranges.
- `renderCards()` and `makeRecordList()`: render the cards and newest-first dated records.
- `buildNote()`: creates the editable note draft.

### 6. Demonstrate how the app uses and presents the data

Show the selected patient’s demographics, then a few cards and their matching dated records. Explain the current limited screening prompts:

- Colorectal screening: ages 45–75; ages 76–85 receive an individualized review cue. The app recognizes a limited set of procedure/test names and typical intervals.
- Breast screening eligibility: ages 40–74, using matching mammography history and a two-year timing cue. The clinician must confirm eligibility and whether a mammogram was screening or diagnostic.
- Prediabetes/type 2 diabetes: ages 35–70; the app checks available BMI and A1C/glucose history. If BMI or diagnosis context is missing, it asks for chart review.
- Blood pressure: paired readings show an adult AHA/ACC range and newest-reading summary. This labels the individual reading, not the patient.
- Immunizations: the app displays the history and has one limited potentially-due Shingrix review prompt for adults 50 or older if no matching completed record is found.

Demonstrate at least one case with multiple dated records so the newest-first order is visible. Open expanded details for a flagged observation to show its exact source value.

Explain missing data clearly: “No matching record in the data returned” means confirm the chart or ask the patient; it does not mean the patient did not receive the service. If a resource query fails, PreventCare shows a partial-data or incomplete-record prompt. If a blood pressure record lacks a complete systolic/diastolic pair or supported units, it shows that the range is unavailable.

### 7. Show the review and note workflow

On one card, select **Reviewed with patient**. On another, select **Deferred by patient** and enter an optional reason or follow-up date. Build the note, review/edit it, and show the copy action.

Explain that the note is a browser-generated draft. The app does not create a FHIR note, write statuses to the chart, or send messages to the provider’s office. The clinician must review and enter any text into the EHR manually. Refreshing or closing the page may discard the choices and draft.

### 8. Explain privacy, limitations, and Kill the Clipboard

Confirm that the demo uses synthetic data from the SMART Health IT sandbox. Explain that `my_web_app` is a public client ID, not a secret. Authorization codes and access tokens are handled at runtime by fhirclient; they are not source-code settings and must not be copied into the repository, screenshots, or submitted materials.

Describe the limitations:

- This is a prototype, not a validated or exhaustive guideline engine.
- It relies on age, available FHIR data, resource status, and display-text matching. It may miss coded records or confuse screening with diagnostic procedures.
- It cannot reliably determine anatomy, family history, symptoms, pregnancy, risk, prior care outside the chart, or whether an abnormal result has received appropriate follow-up.
- Blood pressure ranges are per reading; the app does not average across dates or diagnose hypertension.
- The app does not write to the EHR or persist choices to a server.
- It requests only the first 100 records per resource type.

Kill the Clipboard is **not applicable**: PreventCare is clinician-facing and does not create a patient sharing link, QR code, or portable patient summary.

## Recording checklist

- [ ] Purpose, intended clinician, problem, actions, and improvement beyond the starter
- [ ] Supported sandbox and synthetic patient
- [ ] Actual FHIR resources requested and the patient link in each request
- [ ] `iss`, client ID, scopes, redirect URI, and launch type
- [ ] `FHIR.oauth2.authorize()` and `FHIR.oauth2.ready()`
- [ ] Redirect → authorization response/code → access token → authorized FHIR requests
- [ ] Patient context and at least one related resource example
- [ ] How missing/unavailable data is shown
- [ ] Synthetic data, token/secret protection, and limitations
- [ ] Kill the Clipboard marked not applicable
