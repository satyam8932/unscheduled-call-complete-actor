# Unscheduled Call Complete - GHL

Automates verifying unscheduled call completion in GoHighLevel. Searches for a lead, finds "Call completed" message in conversation, extracts duration, and screenshots if call meets 5-minute threshold.

## Actor IDs

- **Actor ID:** `AN7gXZSQMj4qkfqtt`
- **Platform:** Apify Cloud

## Setup

```bash
cd unscheduled-call-complete-actor
npm install
```

## Refresh Cookies (do this every few days)

```bash
# Set INPUT.json to login mode
echo '{"loginMode": true, "subAccountUrl": "https://app.tjbdigitalservices.com/v2/location/ANY_LOCATION_ID/dashboard", "leadName": "test"}' > storage/key_value_stores/default/INPUT.json

# Run - browser opens, log in, reach any dashboard page
npx tsx src/main.ts

# Cookies saved to storage-state.json
# Copy to appointment-booking-actor too:
cp storage-state.json ../appointment-booking-actor/storage-state.json
```

After login, the script auto-saves once you reach `/dashboard`, `/agency_dashboard`, or `/v2/location/*`.

## Run Locally

```bash
# Set input
echo '{"subAccountUrl": "https://app.tjbdigitalservices.com/v2/location/LOCATION_ID/dashboard", "leadName": "Lead Name"}' > storage/key_value_stores/default/INPUT.json

npx tsx src/main.ts

# Or watch the browser while it runs
HEADLESS=false npx tsx src/main.ts
```

## Run on Cloud (API call)

```json
{
  "subAccountUrl": "https://app.tjbdigitalservices.com/v2/location/LOCATION_ID/dashboard",
  "contactId": "CONTACT_ID",
  "phone": "(555) 010-1234",
  "leadName": "Lead Name",
  "storageState": { /* contents of storage-state.json */ }
}
```

Cloud requires `storageState` field with full cookie JSON.

## Deploy

```bash
APIFY_TOKEN=your_token apify push --build-tag candidate --force   # "latest" is untouched
# test: start a run with ?build=<new build number>
apify builds add-tag -b BUILD_ID -t latest                        # promote
```

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| subAccountUrl | string | yes | GHL sub-account dashboard URL |
| contactId | string | one of these three | GHL contact ID (15-30 letters/digits). Tried first |
| phone | string | one of these three | Phone number, any format. Tried second |
| leadName | string | one of these three | Lead name. Tried last. Placeholders like "There", "Lead" or "Unknown" count as missing |
| storageState | object | cloud only | Browser session JSON |
| loginMode | boolean | no | Opens browser for manual login |
| screenshotOnly | boolean | no | Skip call search, just screenshot conversation |
| alwaysScreenshot | boolean | no | Full mode only: take the call screenshot even if the call is under the 5:00 threshold (duration and meetsThreshold still reported as normal) |

## Output

```json
{
  "leadFound": true,
  "leadName": "Lead Name",
  "callFound": true,
  "duration": "5:23",
  "durationSeconds": 323,
  "meetsThreshold": true,
  "screenshotUrl": "https://api.apify.com/v2/key-value-stores/STORE_ID/records/call-screenshot",
  "error": null,
  "lookupMethod": "contactId",
  "contactUrl": "https://app.tjbdigitalservices.com/v2/location/LOCATION_ID/contacts/detail/CONTACT_ID",
  "contactId": "CONTACT_ID",
  "phone": "(555) 010-1234",
  "searchHint": "You can search for this lead in GHL with (555) 010-1234"
}
```

### How the lead is found

The first lookup that opens a contact wins, and `lookupMethod` says which one it was (`null` if none did):

1. **contactId**: the run's first page load is the contact page itself, `/v2/location/<locationId>/contacts/detail/<contactId>` (no dashboard), with up to 60s for the conversation panel. A sign-in form there returns `LOGIN_REQUIRED`. Falls back to the dashboard search if GHL redirects away from that ID, says the contact was not found, or shows no panel in time. With nothing else to search by, a panel that never shows is retried once on a fresh page instead. The location ID comes from `subAccountUrl`.
2. **phone**: loads the dashboard, then searches the digits (without a leading US "1") in global search, under Contacts. A single result is opened. With several, `leadName` picks one; without a usable name the actor does not guess.
3. **leadName**: the name search. Sending only `subAccountUrl`, `leadName` and `storageState` still works as before.

The last five output fields are on every result, including "not found", login errors and the fallback. `searchHint` uses the phone, or the name when there is no phone. `contactUrl` is the contact that was opened; on a login error or a page that would not load it is the link built from `contactId`, and it is `null` when that contact was not found.

### Timing logs

Lines starting with `[timing]` give how long each stage took and how far into the run it ended: contact page load, panel visible, fallback start, dashboard load, conversation ready, screenshot saved.

### When GHL won't load (fallback)

The actor never crashes. Each run always pushes exactly one dataset item and exits with code 0, so Apify does not restart it.

- If anything fails, the full process runs once more from the start on a fresh page (contact page first when there is a `contactId`).
- The retry is skipped if more than 230s have passed.
- Every run finishes within 300s. The dashboard search after a contact page that did not open is only started with about 90s left, and a run still working at 275s stops. Both return an `ACTOR_ERROR` with a picture of the page.
- If the last attempt also fails, the actor saves a screenshot of whatever the page shows under the key `page-fallback` and returns it as `screenshotUrl`, with `leadFound: false`, the call fields cleared, and `pageUrl` set to the page's URL. The `error` is either:
  - `DASHBOARD_NOT_LOADED: ...` when the GHL dashboard never loaded, or
  - `ACTOR_ERROR: <original message>` when the dashboard loaded but something later broke (search, scroll, screenshot).
- `LOGIN_REQUIRED` and "lead not found" are normal results and are not retried.

## Config

- **RAM:** 2048MB
- **Timeout:** 3600s
- **Duration threshold:** 5 minutes (300s)
