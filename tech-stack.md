# MailBot: Tech Stack

## Android app
| Layer | Choice | Why |
|---|---|---|
| Language | Kotlin | the standard language for Android |
| UI | Jetpack Compose | less code for chat screens |
| Structure | MVVM (ViewModel, Repository) | easy to test |
| Networking | Retrofit and OkHttp | calls the backend and the Gmail API |
| Local data | Room (history), DataStore (settings) | everything personal stays on the phone |
| Sign-in | Credential Manager (Sign in with Google) | no passwords |
| Gmail permission | Google Identity Services `AuthorizationClient`, scope `gmail.send` | the app gets a short-lived access token |
| Testing | JUnit, Compose UI tests | |
| Tool | Android Studio | |

## Backend (small)
| Layer | Choice | Why |
|---|---|---|
| Framework | Laravel (PHP 8.3+) | already familiar |
| Job | one endpoint, `POST /api/draft` | message in, draft email out |
| AI | Claude API (official Anthropic PHP SDK) | Hindi, Hinglish or English to a formal email |
| AI model | `claude-opus-5-5` | `claude-haiku-5-5` is a cheaper option |
| Access check | verify the Google ID token, allow only my account | stops others using my API key |
| Database | none needed | settings and history are on the phone |

## Backend settings in `.env`
```
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-opus-5-5
GOOGLE_WEB_CLIENT_ID=
ALLOWED_EMAIL=
```
`.env` is never committed to Git.

## Google Cloud setup
- Enable the Gmail API.
- Create an Android OAuth client (package name and SHA-1 fingerprint).
- Create a Web OAuth client (its ID is used to verify the sign-in on the backend).
- Add my account as a test user.

## Security
- No Claude API key inside the APK.
- No Gmail password stored anywhere.
- Gmail access tokens are not saved by the backend; the app sends the email itself.
- HTTPS only.

## Hosting
- Development: Android Studio emulator or my phone, with the backend on the PC.
- Production: backend on any PHP host with HTTPS; the app installed as a signed APK.

## Alternative
Flutter could replace Kotlin if an iPhone version is wanted later.
