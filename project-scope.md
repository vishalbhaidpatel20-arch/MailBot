# MailBot: Project Scope

## Goal
An Android app that sends a correctly formatted leave email to HR when I chat with it.

## In scope (first version)
- Sign in with Google on the phone
- Permission to send email from my Gmail account (send permission only)
- Settings: my name, employee ID, HR email, optional CC, email format
- Chat screen where I describe my leave in English, Hindi or Hinglish
- AI-written subject and body in English, with leave dates worked out
- A follow-up question when information is missing (for example, the date)
- Preview with Send, Edit and Cancel
- Sending through the Gmail API
- History of sent and failed emails, stored on the phone
- A small backend that calls the AI, so the API key is not inside the app

## Out of scope (first version)
- iPhone app or website
- Publishing on the Play Store (the app is installed directly on my phone)
- Reading or searching my inbox
- Reading HR's replies or tracking leave approval
- Leave balance calculation
- Sending without confirmation
- Sending while offline
- Other email providers (Outlook and so on)
- Voice input
- Multiple companies or an admin panel

## Later ideas
- Voice input
- Home screen shortcut or widget
- More mail types (work from home, late arrival)
- Play Store release
- Show HR's reply (needs extra Gmail permission)

## Rules
- HR's email comes from saved settings. The AI never chooses the recipient.
- Every email is previewed and confirmed before sending.
- The AI API key stays on the backend, never in the app or in Git.
- The backend accepts requests only from my signed-in Google account.
- Only the details needed for the email are sent to the AI service.

## Assumptions
- I have an Android phone with Google Play services.
- I have a Gmail account that is allowed to use the Gmail API.
- I have a Google Cloud project and a Claude API key (the API is paid).

## Risks
| Risk | What to do |
|---|---|
| AI gets the date or reason wrong | Preview and confirm before sending |
| Google permission may expire after about 7 days while the OAuth app is in "Testing" | Move the publishing status to "In production" for long-term use |
| A company Google Workspace account may block the app | Ask the admin, or use a personal Gmail account |
| Same email sent twice | Disable Send once it is pressed |
| Phone has no internet | Keep the draft and show an error |
