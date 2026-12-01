# MailBot: Implementation Plan (Android)

## Architecture
```
Android app  --- my message --->  Laravel backend  --->  Claude API
Android app  <--- draft email ---  Laravel backend
     |
Preview, then my confirmation
     |
Gmail API (called from the phone)  --->  HR's inbox
```

## Folders
```
MailBot/
  android/    Kotlin app
  backend/    Laravel API
```

## Data on the phone
| Store | Holds |
|---|---|
| DataStore | my name, employee ID, HR email, CC, email format |
| Room table `leave_mails` | subject, body, leave dates, status (draft / sent / failed), sent time |

## Draft API
`POST /api/draft` receives my message, today's date (`Asia/Kolkata`), the email format, my name and
employee ID. It returns:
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
If `missing_info` is not empty, the chatbot asks me before showing a draft.
HR's email is not sent to the AI.

## Phases

### Phase 1: Setup (about 2 days)
- [ ] Install Android Studio and run an empty Compose app on my phone
- [x] Create the Laravel backend
- [ ] Build the settings screen (HR email, CC, name, employee ID, format)

**Done when:** settings are still there after restarting the app.

### Phase 2: Google sign-in and Gmail (about 3 days)
- [ ] Create the Google Cloud project, enable the Gmail API, create both OAuth clients
- [ ] Add Sign in with Google
- [ ] Ask for the `gmail.send` permission
- [ ] Send a test email to myself from the phone

**Done when:** the test email arrives.

### Phase 3: AI draft backend (about 2 days)
- [ ] Add the Claude API key to `.env`
- [ ] Build `POST /api/draft` with structured output
- [ ] Verify the Google ID token and allow only my account
- [ ] Validate the returned dates and fields

**Done when:** "I can't come tomorrow, I have a fever" returns a correct draft.

### Phase 4: Chat screen (about 3 days)
- [ ] Chat message list and input box
- [ ] Draft card showing To, Subject and Body
- [ ] Send, Edit and Cancel buttons
- [ ] Follow-up questions and changes by chat ("make it shorter")

**Done when:** I can reach a final draft without leaving the chat.

### Phase 5: Send and history (about 2 days)
- [ ] Send through the Gmail API
- [ ] Prevent double sending
- [ ] Handle no internet and expired permission
- [ ] History screen

**Done when:** one press sends exactly one email and it appears in history.

### Phase 6: Testing and release (about 2 days)
- [ ] Test with my own email in place of HR's
- [ ] Test "tomorrow", "day after tomorrow", "Monday to Wednesday"
- [ ] Deploy the backend with HTTPS
- [ ] Build a signed APK (add its SHA-1 to the Android OAuth client)

**Done when:** a real leave email reaches HR from my phone.

## Estimate
About 14 working days. Longer if Kotlin is new to me or the work is part-time.

## First usable version
Sign in, type a message, check the draft, press Send. History comes later.
