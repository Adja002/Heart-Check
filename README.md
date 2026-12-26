# Heart Check (Vérifiez votre cœur)

**App:** https://adja002.github.io/Heart-Check/<br>
**Repository:** https://github.com/Adja002/Heart-Check

Heart Check helps adults in Canada prepare to talk to their healthcare provider by comparing their latest blood pressure with the 2025 Canadian cutoff and estimating their heart and stroke risk. In May 2025, the cutoff for high blood pressure became 130/80 mm Hg, so a reading that was below the old cutoff may be at or above the new one, and the patient may not know.

It does not diagnose, recommend treatment or replace a healthcare provider.

This is a demo version, built for the HL7 "Break the Code" program. All the patients are synthetic (computer-made), not real people. Please don't enter real health information.

## What the app does

1. **See my blood pressure** shows the latest complete reading and compares it with 130/80.
2. **Estimate my heart and stroke risk** asks four questions and gives an approximate 10-year risk, for ages 30 to 74.
3. **Share with my provider** creates a QR code for a small, encrypted Heart Check summary.

The app works in English and French.

## Test

**Page to open:** https://adja002.github.io/Heart-Check/ (the **Sign in** button opens `launch.html`)

**Sandbox:** SMART Health IT, FHIR R4. Test users are already available and the password is already filled in, so you only need to choose a user.

1. Press **Sign in**. Choose any user, press **Login**, then **Approve**.
2. Press **See my blood pressure**. You see the latest reading, its date and a message based on the result: below the cutoff, at or above the cutoff, or very high. If the reading was taken before the cutoff changed in May 2025, a note also tells you.
3. Press **Back**, then **Estimate my heart and stroke risk**. Answer the four questions (all are required) and press **See my estimate**. You see your estimated risk on a scale. If the user is not between 30 and 74 years old, the app explains why it can't give an estimate.
4. Press **Back**, then **Share with my provider**. Press **Create my QR code** and scan it with a phone.
5. Press **EN** or **FR** at any time to change the language.
6. Go back to the home page and press **Sign out**.

## What I added to the starter app, and why

| Feature | Why I added it | How it affects the app |
| --- | --- | --- |
| Blood pressure check | The Canadian cutoff changed in May 2025, and an older reading may now be at or above it | The patient sees how their latest reading compares with 130/80. A note appears if the reading was taken before the change. |
| Heart and stroke risk estimate | One blood pressure number does not show the whole picture. Age, smoking and diabetes count too. | The patient answers four questions and gets an approximate 10-year risk to talk about with their provider |
| Risk scale and "Why this number?" | A percentage alone is hard to understand | The patient sees if the result is Low, Medium or High, and what affects it |
| Small Heart Check summary | The starter app already had a QR code, but it shared a full summary. The provider needs only the measurements the app uses. | The same QR code now shares a short, encrypted summary |
| Clear messages for missing data | "Not found" and "could not load" do not mean the same thing | The patient knows if a value is not in the record, or if they should try again |
| English and French | Both are official languages in Canada | One button changes all the app's own text, and the answers stay |

## Scopes (permissions)

The app only reads data. It asks for three permissions:

| Scope | Why it is needed |
| --- | --- |
| `launch/patient` | Tells the app which patient was chosen at sign-in |
| `patient/Patient.read` | Name, birth date and sex |
| `patient/Observation.read` | Blood pressure, height, weight and BMI |

## FHIR requests

After sign-in, the app reads two resources, Patient and Observation, only for the selected patient. `{id}` is the patient ID that comes with the access token. It is never written in the code.

```http
GET Patient/{id}
GET Observation?patient={id}&code=http://loinc.org|85354-9,http://loinc.org|55284-4&_sort=-date&_count=50
GET Observation?patient={id}&code=http://loinc.org|8302-2&_sort=-date&_count=50
GET Observation?patient={id}&code=http://loinc.org|29463-7&_sort=-date&_count=50
GET Observation?patient={id}&code=http://loinc.org|39156-5&_sort=-date&_count=50
```

| Request | What it gets | Where it appears |
| --- | --- | --- |
| Patient | Name, birth date and sex | Home page, risk estimate, shared summary |
| `85354-9` (or the older `55284-4`) | Blood pressure: top number `8480-6` and bottom number `8462-4` | Blood pressure page. The top number is also used in the risk estimate. Shared summary |
| `8302-2` and `29463-7` | Height and weight | Home page, BMI for the risk estimate, shared summary |
| `39156-5` | Recorded BMI | Used only if height or weight is missing |

Access to the patient's record is **read only**. The app never creates, changes or deletes anything on the FHIR server.

**Missing data:** if a value is missing, the home page shows "Not recorded", and the other pages say that it was not found. If a request fails, the app says "We couldn't load this information. Please try again."

## Sequence diagram

```mermaid
sequenceDiagram
    actor P as Patient
    participant L as launch.html
    participant S as SMART sandbox sign-in
    participant I as index.html
    participant F as FHIR server
    participant D as Public demo server
    actor H as Healthcare provider

    P->>L: Press Sign in
    L->>S: authorize() with scope, redirectUri and PKCE challenge
    P->>S: Sign in and allow access
    S->>I: Send the patient back with a code
    I->>S: ready() sends the code and PKCE verifier
    S->>I: Access token and patient ID
    I->>F: Read Patient
    I->>F: Read blood pressure, height, weight and BMI (Observation)
    F->>I: Results, newest first
    P->>I: See my blood pressure
    I->>I: Compare the reading with 130/80
    P->>I: Answer four questions
    I->>I: Calculate the risk in the browser (nothing is sent)
    P->>I: Create my QR code
    I->>I: Encrypt the small summary
    I->>D: Store the encrypted copy
    I->>P: Show the QR code
    H->>D: Scan the code and get the encrypted copy
    H->>H: The viewer opens it with the key in the link
```

<details>
<summary><strong>How sign-in works: SMART settings, PKCE and access token</strong></summary>

The `fhirclient` library handles these steps:

1. `launch.html` calls `FHIR.oauth2.authorize()`. The library finds the sign-in address, makes a secret random value (the **code verifier**) and sends only a scrambled version of it (the **code challenge**) with the request.
2. The patient signs in and approves the three permissions on the sandbox page.
3. The sandbox sends the patient back to `index.html` with a short-lived **authorization code**.
4. `FHIR.oauth2.ready()` sends the code and the original code verifier to the sandbox. The sandbox checks that they match the challenge. This is **PKCE**: a stolen code is useless without the verifier.
5. The sandbox returns an **access token** and the patient ID. The library adds the token to each FHIR request.

**How long access lasts:** the sandbox token lasts one hour. The library keeps it in the browser's session storage, so the patient stays signed in if they reload the page. The app does not ask for longer access (`offline_access`), so after one hour the patient signs in again. **Sign out** deletes the token from the browser.

| Setting | Where | What it does |
| --- | --- | --- |
| Launch type | `launch.html` | Standalone launch: the patient opens the app directly, not from inside a health record system. The app already has the server address, and the patient is chosen at sign-in (`launch/patient`). |
| `iss` | `launch.html` | The base address of the FHIR server: `https://launch.smarthealthit.org/v/r4/sim/.../fhir`. The middle part holds the sandbox settings, which `launch.html` fills in. The library reads `/.well-known/smart-configuration` there to find the sign-in and token addresses. |
| `clientId` | `launch.html` | The public name of the app. It is not a password. A client secret is private, so a browser app like this one cannot keep one and does not use one. An access token is a temporary key, given after sign-in. |
| `scope` | `launch.html` | The permissions the app asks for. The server can give fewer. If a request is refused, the app says it could not load that information. |
| `redirectUri` | `launch.html` | The page the patient returns to: `index.html`. On a real server it must match the address registered for the app, so that the sign-in code is not sent to another site. |
| `FHIR.oauth2.authorize()` | `launch.html` | Starts sign-in by sending the browser to the authorization server. |
| `FHIR.oauth2.ready()` | `index.html` | Runs when the patient returns. It exchanges the code for an access token and gives a FHIR client, which makes the requests. |

</details>

<details>
<summary><strong>Program requirements</strong></summary>

| Requirement | How Heart Check meets it |
| --- | --- |
| Launch and connect | Standalone SMART launch with the SMART Health IT R4 sandbox |
| Retrieve relevant FHIR data | Patient, and Observations for blood pressure, height, weight and BMI, only for the patient chosen at sign-in |
| Do something with the data | Compares blood pressure with 130/80, estimates risk and shows it on a scale |
| Change the starter app | See "What I added to the starter app, and why" |
| Present information accurately | Shows units and dates. A missing value shows "Not recorded" or "not found". "Not found" and "could not load" are different messages. It never guesses a missing value. |
| Sharing (Kill the Clipboard) | Encrypted Heart Check summary, SMART Health Link and QR code |

</details>

<details>
<summary><strong>More information: risk formula, privacy and limits</strong></summary>

### Risk formula

The estimate uses the Framingham general cardiovascular risk formula, office-based version with BMI. It uses age, sex, BMI, the top blood pressure number, blood pressure medicine, smoking and diabetes. Race is not part of this formula.

| Level | 10-year risk |
| --- | --- |
| Low | under 10% |
| Medium | 10% to under 20% |
| High | 20% or more |

### Privacy

Designed with HIPAA, HITECH and PHIPA privacy principles in mind. Not certified or approved for real patient data.

- The risk is calculated in the browser. The answers are not sent, saved or shared.
- The answers are cleared when the patient signs out.
- The sign-in library (`fhirclient`) keeps the access token and patient ID in the browser's session storage. Signing out clears them. The app also remembers the chosen language there.
- The QR code link contains the key. Anyone who has the link can open the summary.

### Limits

- Use test data only.
- The app does not diagnose. One reading is not a diagnosis.
- The 130/80 cutoff is for adults aged 18 and older. It is not for people who are pregnant or trying to become pregnant. The app does not know if a patient is pregnant, so it shows this as a note.
- If the patient is under 18, the app shows the reading but does not compare it with 130/80.
- The estimate may be higher than the real risk.
- The estimate is only for ages 30 to 74, and only for people without heart or blood vessel disease.
- The formula only has versions for male and female.
- An old reading may not match the patient's health today.
- Sharing depends on a public demo server and a public viewer. They may stop working.

</details>

## Publish on GitHub Pages

1. Put `index.html`, `launch.html`, `README.md` and `.nojekyll` at the root of the repository, on the `main` branch.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. Wait for the page to publish, then open `https://<owner>.github.io/<repo>/`.

The repository name is part of the address. If the repository is renamed, the address changes too, and the old address shows a 404 page.

## Sources

- Hypertension Canada guideline, CMAJ, 2025: https://www.cmaj.ca/content/197/20/E549
- Framingham general cardiovascular risk, D'Agostino and others, Circulation, 2008: https://pubmed.ncbi.nlm.nih.gov/18212285/
