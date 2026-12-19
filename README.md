# PreventCare

PreventCare helps primary care clinicians spot preventive care needs during an adult patient’s visit. It brings screening, vaccination, and test history into one view, highlights items to review, and supports visit note drafting. The app uses synthetic data and is a prototype, not a substitute for clinical judgment.

## GitHub Repository 
https://github.com/C6arcia/PreventCare.git

## Application Link
https://c6arcia.github.io/PreventCare/launch.html
### see launch instructions below 

## Launch Instructions

1. Open the [SMART Health IT App Launcher](https://launch.smarthealthit.org/).
2. Choose **Provider EHR Launch** and **FHIR R4**.
3. Use synthetic patient data in the sandbox.
4. When asked for the app launch URL, enter:

   `https://c6arcia.github.io/PreventCare/launch.html`

   The app uses the public client ID `my_web_app`; there is no client secret to enter.
5. Start the launch and authorize the requested access in the sandbox.
6. The sandbox should return you to PreventCare with the selected patient’s record.

A successful launch shows the patient’s name and details, followed by preventive care review cards, relevant history, and a note draft. Start each session from the launcher; opening or refreshing `index.html` directly may produce “No state parameter found” because the SMART launch context is missing.

## 1: PreventCare Purpose

PreventCare is designed for primary care clinicians reviewing preventive care with an adult patient. Screening, vaccination, and follow-up history can be spread across the chart, making it hard to see what may need attention. The dashboard brings relevant patient details and records together, highlights items for review, and helps the clinician draft a visit note.

Its prompts use selected recommendations from the U.S. Preventive Services Task Force (USPSTF) and the CDC adult immunization schedule. Blood pressure categories use the 2025 AHA/ACC guideline. These guidelines are linked in the app; the prompts are built into its code and are not fetched live.

Compared with the SMART app starter, PreventCare adds a patient launch, a preventive care dashboard, age and clinical history based prompts, and a visit note drafting tool.

## 2: FHIR Data Retrieval and Use

The app connects to the SMART Health IT FHIR R4 sandbox. After authorization, `index.html` uses `FHIR.oauth2.ready()` from the `fhirclient` library to complete the SMART return flow and prepare an authorized client.

For the patient supplied by the SMART launch, it reads:

| Resource | How the app uses it: |
|---|---|
| `Patient` | Displays the patient’s name, age, and deceased status when recorded. |
| `Condition` | Provides condition history for review. |
| `Observation` | Displays clinical measurements and results, including blood pressure and screening-related results. |
| `Immunization` | Shows vaccination history and supports vaccine review prompts. |
| `Procedure` | Shows recorded screening procedures such as colonoscopy. |
| `Encounter` | Provides encounter history for context. |

These resources are searched in the selected patient’s context. The returned records are used together: the `Patient` resource provides demographic context, and the other resources provide recorded history that may inform the dashboard’s prompts. The app sorts history by date where available and limits each request to the first 100 records.

## 3: SMART Workflow and Settings

PreventCare uses a **Provider EHR Launch** from the SMART Health IT launcher with the **FHIR R4** sandbox. The launcher supplies the FHIR server base URL (`iss`) and launch context, including the selected patient. The app uses that server’s SMART authorization configuration to find the authorization and token endpoints.

The authorization code is exchanged for an access token through the `fhirclient` SDK. The SDK handles protocol details; the app uses the resulting authorized client for FHIR requests.

| Setting | What it means in this app: |
|---|---|
| **Launch type** | Provider EHR launch. The sandbox starts the app and supplies server and patient context. |
| **FHIR server base URL (`iss`)** | Supplied at launch by the SMART sandbox; the app does not hard-code a patient or server URL. |
| **Client ID** | `my_web_app`, a public client identifier for the app. It is not a password, client secret, or access token. |
| **Scopes** | `launch` receives launch context; `openid` and `fhirUser` request identity context; `patient/Patient.read`, `patient/Condition.read`, `patient/Observation.read`, `patient/Immunization.read`, `patient/Procedure.read`, and `patient/Encounter.read` request patient-scoped read access to the listed resources. The sandbox may grant fewer scopes than requested. |
| **Redirect URI** | `index.html`, which resolves to `https://c6arcia.github.io/PreventCare/index.html`. It must match the app’s configured redirect address so the authorization service can safely return the browser to the app. |
| **Starting authorization** | `launch.html` reads the launch parameters and calls `FHIR.oauth2.authorize(...)`. The browser is redirected to the sandbox to authorize the requested access. |
| **Completing authorization** | `index.html` calls `FHIR.oauth2.ready()`. The SDK handles the return, completes the authorization code and token exchange when needed, and returns an authorized FHIR client. |

## 4: Accurate and Understandable Information

The dashboard presents recorded history and possible follow-up items for clinician review. It formats numeric lab values to two decimal places in the summary and provides more detail in expanded records. Blood pressure readings are shown individually, with a status category for review; the app does not average readings or diagnose hypertension.

A missing record is treated as **“confirm history”** or **“needs chart review,”** not proof that a screening or vaccination was never done. If a FHIR request fails, the app can show the records it did retrieve, but unavailable sections should be reviewed in the chart. The prompts are based on the data available to the app and can miss relevant information not represented in those records.

The app’s suggestions are prompts for clinician review, not clinical orders or individualized medical advice. Age and recognizable history may inform a suggestion, but the app does not know every risk factor, prior care setting, patient preference, or clinical nuance.

## 5: Responsible Development

The SMART Health IT sandbox uses synthetic patient data. Do not enter real patient information.

The client ID is public configuration. The app does not include a client secret. Authorization codes and access tokens are handled at runtime by the SMART client library; they should not be committed to the repository or included in screenshots or submitted materials.

This prototype is read-only. It does not write the note, review decisions, or other changes back to the EHR. The note draft and review statuses are local to the current page and may be lost when it is refreshed. The app also relies on the first 100 results per resource and matches some screening history by displayed names, so its recommendations may be incomplete or inaccurate.

## 6: “Kill the Clipboard”

**Not applicable.** 
PreventCare is designed for clinicians and does not currently create a patient-facing information sharing link, QR code, or SMART Health Link.
