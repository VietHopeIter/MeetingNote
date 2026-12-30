# Schemas

These files describe the shape of the data passed between each part of MeetingNote.
They are templates used for checking data, not the data itself.

| Step | File | From -> to |
|---|---|---|
| 1 | `recording_upload.schema.json` | Browser extension -> backend |
| 2 | `transcript.schema.json` | Speech-to-text -> backend |
| 3 | `meeting_summary.schema.json` | LLM -> backend |
| 4 | `api_response.schema.json` | Backend -> front-end |

## Flow

1. The extension uploads the audio file plus its metadata. The backend creates a `meeting_id`.
2. The audio is converted to text and stored as a transcript.
3. The backend sends the LLM the transcript, the user's notes, the meeting date and the summary
   schema. It validates the reply, then saves it to the database.
4. The front-end requests a meeting and gets its status, plus the summary once it is ready.

## Rules

- **Comments:** JSON does not support `//`, so developer comments use `"$comment"`, which
  validators ignore.
- **Sending the summary schema to the LLM:** first remove every key starting with `$`.
- **Validate the LLM reply** before saving it. If it fails, retry or set the status to `failed`.
- **No missing fields:** every field is always present. Use `null` or `[]` for "nothing".
- **Changing the summary:** edit only `meeting_summary.schema.json`; the API response reuses it.
  Tell the front-end, because what they receive changes too.

## Example API response

```json
{
  "meeting_id": "mtg_123",
  "status": "completed",
  "recorded_at": "2026-01-15T09:00:00+07:00",
  "summary": {
    "title": "Website launch planning",
    "overview": "The team reviewed the website progress. They agreed to launch in February.",
    "topics": [{ "heading": "Progress", "points": ["The home page is finished."] }],
    "decisions": ["Launch in February."],
    "plan": ["Finish testing before launch."],
    "tasks": [{ "description": "Test the contact form", "owner": "Lan", "due_date": null }]
  },
  "error": null
}
```
