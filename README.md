# PreventCare

PreventCare is a clinician-facing SMART on FHIR prototype for primary care. It helps a clinician review preventive-care information for the patient currently open in the EHR, organize follow-up and confirmation prompts, and prepare one editable visit-note draft.

It is a workflow aid, not a clinical decision system. It uses limited age and matching-record rules to suggest screenings for clinician review; it cannot establish that a service is definitively overdue or that a vaccine is due. A missing record in the returned FHIR data is shown as something to confirm, not proof that care was missed.

## Who it is for

Primary care clinicians reviewing preventive care with one patient at a time.

## What it does

- Launches from a simulated EHR with a selected synthetic patient.
- Reads the patient and available Patient, Condition, Observation, Immunization, Procedure, and Encounter resources.
- Places observations with coded abnormal interpretations at the top for clinician review, with multiple results listed separately.
- Shows limited age- and history-based review prompts for colorectal, breast, and prediabetes/type 2 diabetes screening, plus blood pressure history.
- Shows an age-based, potentially due Shingrix review prompt for adults 50 and older when no matching completed record is found; it tells the clinician to confirm history.
- Shows a short app-suggested next step, while the clinician marks only Reviewed with patient or Deferred by patient.
- Captures an optional deferral reason and follow-up date.
- Displays numeric lab values to two decimal places and preserves the original FHIR value in the expanded details.
- Builds one editable visit-note draft that can be reviewed and copied into the chart.

## What is new beyond the starter app

The starter page showed a few selected observations to a patient. PreventCare changes the audience and purpose: it launches in a clinician's EHR context, reads several patient-specific resource types, prioritizes review prompts, records visit decisions in the browser, and assembles a single note draft.

## Run the app

The app is published as a GitHub Pages project site:

- App: https://c6arcia.github.io/PreventCare/
- SMART launch page: https://c6arcia.github.io/PreventCare/launch.html

To try it:

1. Open the SMART Health IT App Launcher at https://launch.smarthealthit.org/.
2. Choose Provider EHR Launch and FHIR R4.
3. Select a synthetic patient and provider.
4. Set the app launch URL to https://c6arcia.github.io/PreventCare/launch.html.
5. Launch the app and complete the sandbox authorization.

Open the app through the launcher each time. Opening the Pages site directly does not provide the SMART authorization state.

## SMART on FHIR workflow and settings

### Launch type and context

PreventCare uses Provider EHR Launch in the SMART Health IT launcher. The simulated EHR supplies the FHIR server issuer (iss) and an opaque launch value (launch) in the URL to launch.html. That launch context identifies the patient selected in the simulated EHR. The app does not hard-code the patient's ID or server URL.

### FHIR server and SMART discovery

The test sandbox is the SMART Health IT R4 server. launch.html takes iss from the launch URL. fhirclient uses the issuer to discover the authorization and token endpoints from the server's SMART configuration (.well-known/smart-configuration).

### Client ID

my_web_app is the public test client ID used by the sandbox. It identifies the app during authorization. It is not a client secret or an access token. A real EHR deployment would require the app to be registered and use the client ID issued for that registration.

### Scopes

launch.html requests the following scopes:

- launch — asks for the EHR launch context, including the selected patient.
- openid and fhirUser — request the authenticated user's identity context.
- patient/Patient.read — read the selected patient's demographics.
- patient/Condition.read, patient/Observation.read, patient/Immunization.read, patient/Procedure.read, and patient/Encounter.read — read those resource types for the selected patient.

The authorization server may grant fewer scopes than requested. The server can also deny an individual FHIR request. The page shows a partial-data message when a resource query fails.

### Redirect URI

redirectUri: index.html tells fhirclient to return to the app's index.html after authorization. It resolves to the page under the current GitHub Pages site. A production registration must allow the exact redirect URI used by the app.

### Starting and completing authorization

In launch.html, FHIR.oauth2.authorize() starts SMART authorization. The library reads iss and launch from the EHR launch URL, discovers the authorization server, and sends the browser through the authorization-code flow.

After authorization, the server redirects the browser to index.html with the authorization response. FHIR.oauth2.ready() restores the SMART client and completes the token handling. The app then makes authorized FHIR requests. The library manages the protocol details; it does not make the app's FHIR requests on its own.

## FHIR requests and how records relate

index.html gets the selected patient ID from client.patient.id. It reads the Patient resource with client.patient.read(), then searches each resource type using that same patient context:

- Condition?patient={patientId}
- Observation?patient={patientId}
- Immunization?patient={patientId}
- Procedure?subject=Patient/{patientId}
- Encounter?patient={patientId}

Each response is a FHIR search Bundle; the app reads its entry[].resource values to build the patient context and review cards. Requests ask for up to 100 records per type.

Examples of processing in index.html:

- isAbnormal() looks for coded high, low, abnormal, or critical interpretation values. Matching results are shown on separate lines; the prompt does not infer a follow-up order or due date.
- Numeric lab values are formatted to two decimal places for display. Expanded result details show the original FHIR values.
- The blood-pressure prompt lists paired readings with adult AHA/ACC ranges and a latest-reading summary. Each label describes an individual reading, not a patient diagnosis; the app does not average readings across dates or know the measurement setting.
- The colorectal screening prompt uses age, matching completed records, and a limited set of recognized test intervals (colonoscopy, FIT/FOBT, stool DNA-FIT, sigmoidoscopy, and CT colonography). It says “potentially due” when a recognized interval has elapsed and asks the clinician to verify history, results, risk, and follow-up.
- The breast-screening prompt appears by age 40–74 and uses mammography history with a 2-year interval cue. It asks the clinician to confirm eligibility, anatomy, prior surgery, risk, and whether the record was screening or diagnostic.
- The diabetes screening prompt appears at ages 35–70. It checks recorded BMI against the USPSTF overweight threshold and reviews available A1C/glucose history; missing BMI or condition data prompts chart review. A normal result within 3 years is only a timing cue, not proof that the patient is eligible or that screening is complete.
- For adults aged 50 or older, the immunization card can show a potentially due recombinant zoster vaccine (Shingrix) prompt if no matching completed record is found. It asks the clinician to confirm outside records and history; it does not say the patient is unvaccinated or that a dose is definitely due.
- The app-suggested next step (for example, review chart or ask patient) is generated by the app. The clinician records only whether the item was reviewed or deferred.

The app links to the USPSTF recommendation list, blood-pressure guidance, colorectal guidance, breast-screening guidance, and diabetes-screening guidance, plus the AHA/ACC blood-pressure categories and CDC adult immunization schedule. Clinicians should check the linked sources and the complete chart.

## Visit-note workflow

Review statuses and note details are held in the browser page. Build / refresh note assembles the status groups and optional deferral details into one editable text area. Copy note copies the draft for clinician review. The app does not create or update a FHIR note, and does not write review statuses back to the EHR. Refreshing or closing the page may discard the draft and selections.

## Synthetic data and privacy

The app is intended to use synthetic data from the SMART Health IT sandbox. Use synthetic patients for the project demo.

The repository contains a public client ID, not a password or client secret. OAuth access tokens are handled at runtime by fhirclient in the browser; do not paste tokens, authorization codes, passwords, or real patient data into source files, commits, screenshots, or submitted materials.

## Limitations

- The current review prompts are a prototype, not a complete or validated guideline engine.
- The app relies on the data and permissions returned by the sandbox. An absent or inaccessible resource does not establish that the care was not provided.
- Screening history matching is limited by coded data and display-text keywords; coded records without matching displays may not be recognized.
- The abnormal-result prompt depends on interpretation coding. It does not diagnose, determine urgency, or infer a follow-up plan.
- The only vaccine-specific prompt is a limited age-based Shingrix history check for adults 50 and older. It relies on displayed vaccine names and cannot recognize every coded record.
- Screening rules are limited to a few common age- and history-based examples. The app does not cover all recommended services, calculate individual risk, reliably identify anatomy or eligibility, distinguish all screening tests from diagnostic tests, or account for symptoms, contraindications, family history, or care outside this chart.
- The app requests at most 100 records per resource type and does not currently follow additional search pages.
- Review choices and the note are not persisted to the server or patient chart.

## Kill the Clipboard

Not applicable. PreventCare is a clinician-facing review workflow and does not create a patient sharing link, QR code, or patient summary for transfer.

## Files

| File | Purpose |
| --- | --- |
| index.html | Clinician review interface, SMART callback, FHIR reads, review statuses, and editable note draft. |
| launch.html | Provider EHR launch and FHIR.oauth2.authorize() call. |
| health.html | Static hosting smoke check. |
| .nojekyll | Tells GitHub Pages to serve the files as-is. |
| README.md | Project purpose, workflow, resource mapping, and limitations. |
