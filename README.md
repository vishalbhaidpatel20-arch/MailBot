# MailBot

An Android chatbot that writes your leave email and sends it to HR from your Gmail account.

You type something like *"I am not feeling well, I cannot come tomorrow."* MailBot turns it into a formal email, shows it to you, and sends it only after you confirm.

## Contents

1. [The problem](#1-the-problem)
2. [How it works](#2-how-it-works)
3. [Features](#3-features)
4. [Rules and security](#4-rules-and-security)
5. [Technology](#5-technology)
6. [Technical details](#6-technical-details)
7. [Build plan](#7-build-plan)
8. [Requirements and risks](#8-requirements-and-risks)

---

## 1. The problem

HR wants every leave request sent by email in a set format. Each time, you have to open Gmail, find HR's address, follow the format, explain the reason and send it. This is repetitive, especially when you are unwell or busy.

**User:** one employee (you). It may later be offered to colleagues.

**MailBot is successful if:**

- A leave email can be sent in under one minute.
- You never type HR's email address after the first setup.
- The email follows the required format and has the correct dates.
- No email is sent without your confirmation.
- Your Gmail password is never stored.

## 2. How it works

1. You describe your leave in English, Hindi or Hinglish.
2. The AI writes a short, formal subject and body in English and works out the dates.
3. If something is missing (such as the date), the chatbot asks you.
4. You see a preview with **Send**, **Edit** and **Cancel**.
5. When you press Send, the email goes to HR from your Gmail account.

```
Android app  -- your message -->  Backend  -->  Claude AI
Android app  <-- draft email ---  Backend
     |
You check it and press Send
     |
Gmail (called directly from the phone)  -->  HR's inbox
```

## 3. Features

### In the first version

- Sign in with Google
- Permission to send email only (no access to read your inbox)
- Settings: your name, employee ID, HR email, optional CC and email format
- Chat screen, including follow-up questions and changes such as *"make it shorter"*
- Email preview and sending
- History of sent and failed emails, stored on the phone
- A small backend (server) that calls the AI, so the secret key is not inside the app

### Not in the first version

- iPhone app or website
- Play Store release (the app is installed directly on your phone)
- Reading or searching your inbox
- Reading HR's replies or tracking leave approval
- Leave balance calculation
- Sending without confirmation
- Sending while offline
- Other email providers, such as Outlook
- Voice input
- Support for multiple companies, or an admin panel

### Ideas for later

- Voice input
- Home screen shortcut or widget
- More email types, such as work from home or late arrival
- Play Store release
- Showing HR's reply (needs an extra Gmail permission)

## 4. Rules and security

**The email**

- HR's address comes from your saved settings. The AI never chooses the recipient.
- Every email is previewed and confirmed before it is sent.

**Your data**

- Only the details needed to write the email are sent to the AI. HR's address is not sent.
- Settings and history stay on your phone.
- No Gmail password is stored anywhere.
- The backend does not save Gmail access tokens. The app sends the email itself.

**The backend**

- It accepts requests only from your signed-in Google account.
- The AI key stays on the backend, never in the app (APK) or in Git.
- All connections use HTTPS.

## 5. Technology

### Android app

| Part | Choice | Reason |
|---|---|---|
| Language | Kotlin | Standard language for Android |
| Screens | Jetpack Compose | Less code for chat screens |
| Code structure | MVVM (ViewModel, Repository) | Easy to test |
| Networking | Retrofit and OkHttp | Calls the backend and Gmail |
| Storage | Room (history), DataStore (settings) | Personal data stays on the phone |
| Sign-in | Credential Manager (Sign in with Google) | No passwords |
| Gmail permission | `AuthorizationClient`, scope `gmail.send` | Gives a short-lived access token |
| Testing | JUnit, Compose UI tests | |
| Tool | Android Studio | |

### Backend

| Part | Choice | Reason |
|---|---|---|
| Framework | Laravel (PHP 8.3+) | Already familiar |
| Job | One endpoint, `POST /api/draft` | Takes a message, returns a draft email |
| AI | Claude API (official Anthropic PHP SDK) | Turns English, Hindi or Hinglish into a formal email |
| AI model | `claude-opus-5-5` | `claude-haiku-5-5` is a cheaper option |
| Access check | Verifies the Google ID token | Stops others using your AI key |
| Database | None | Settings and history are on the phone |

**Hosting**

- While developing: Android Studio emulator or your phone, with the backend on your PC.
- In real use: backend on any PHP host with HTTPS, and a signed APK on your phone.

**Alternative:** Flutter could replace Kotlin if you later want an iPhone version.

## 6. Technical details

### Folders

```
MailBot/
  android/    Kotlin app
  backend/    Laravel API
```

### Data stored on the phone

| Store | Holds |
|---|---|
| DataStore | Name, employee ID, HR email, CC, email format |
| Room table `leave_mails` | Subject, body, leave dates, status (draft / sent / failed), sent time |

### Draft API

`POST /api/draft`

**The app sends:** your message, today's date (`Asia/Kolkata` time zone), the email format, your name and your employee ID.

**The backend returns:**

```json
{
  "leave_from": "2026-11-27",
  "leave_to": "2026-11-27",
  "leave_type": "sick",
  "subject": "Leave Request - 27 November 2026",
  "body": "Dear Sir/Madam, ...",
  "missing_info": []
}
```

If `missing_info` is not empty, the chatbot asks you for those details before showing a draft.

### Backend settings (`.env` file)

```
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=claude-opus-5-5
GOOGLE_WEB_CLIENT_ID=
ALLOWED_EMAIL=
```

Never commit `.env` to Git.

### Google Cloud setup

1. Create a Google Cloud project.
2. Enable the Gmail API.
3. Create an **Android** OAuth client (package name and SHA-1 fingerprint).
4. Create a **Web** OAuth client (the backend uses its ID to verify your sign-in).
5. Add your account as a test user.

## 7. Build plan

About **14 working days**. It will take longer if Kotlin is new to you or you work part-time.

**First usable version:** sign in, type a message, check the draft, press Send. History comes later.

### Phase 1: Setup (about 2 days)

- [ ] Install Android Studio and run an empty Compose app on your phone
- [x] Create the Laravel backend
- [ ] Build the settings screen

**Done when:** settings are still there after restarting the app.

### Phase 2: Google sign-in and Gmail (about 3 days)

- [ ] Complete the [Google Cloud setup](#google-cloud-setup)
- [ ] Add Sign in with Google
- [ ] Ask for the `gmail.send` permission
- [ ] Send a test email to yourself from the phone

**Done when:** the test email arrives.

### Phase 3: AI draft backend (about 2 days)

- [ ] Add the Claude API key to `.env`
- [ ] Build `POST /api/draft` with structured output
- [ ] Verify the Google ID token and allow only your account
- [ ] Check that the returned dates and fields are valid

**Done when:** *"I can't come tomorrow, I have a fever"* returns a correct draft.

### Phase 4: Chat screen (about 3 days)

- [ ] Message list and input box
- [ ] Draft card showing To, Subject and Body
- [ ] Send, Edit and Cancel buttons
- [ ] Follow-up questions and changes by chat

**Done when:** you can reach a final draft without leaving the chat.

### Phase 5: Send and history (about 2 days)

- [ ] Send through the Gmail API
- [ ] Prevent double sending
- [ ] Handle no internet and expired permission
- [ ] History screen

**Done when:** one press sends exactly one email, and it appears in history.

### Phase 6: Testing and release (about 2 days)

- [ ] Test using your own email address in place of HR's
- [ ] Test the dates *"tomorrow"*, *"day after tomorrow"* and *"Monday to Wednesday"*
- [ ] Deploy the backend with HTTPS
- [ ] Build a signed APK and add its SHA-1 to the Android OAuth client

**Done when:** a real leave email reaches HR from your phone.

## 8. Requirements and risks

### What you need

- An Android phone with Google Play services
- A Gmail account that is allowed to use the Gmail API
- A Google Cloud project
- A Claude API key (the API is paid)

### Risks

| Risk | What to do |
|---|---|
| The AI gets the date or reason wrong | Preview and confirm before sending |
| Google permission may expire after about 7 days while the OAuth app is in "Testing" | Change the publishing status to "In production" for long-term use |
| A company Google Workspace account may block the app | Ask the admin, or use a personal Gmail account |
| The same email is sent twice | Disable Send once it is pressed |
| The phone has no internet | Keep the draft and show an error |
