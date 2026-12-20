# Auction Lot Capture 2

A simple mobile-friendly web app for photographing auction lots and saving each lot into its own Google Drive folder.

## What it does

- Shows the next lot locator code, starting at `1A`
- Lets you take multiple photos for one lot
- Shows a photo counter
- Lets you undo the last photo
- Uploads the lot to Google Drive when you tap **Submit Lot**
- Creates folders like `1A`, `1B`, `1C`
- Saves photos as `1A-1.jpg`, `1A-2.jpg`, etc.
- Advances automatically: `1A` → `1B` → … → `1Z` → `2A` → `2B`.
- Checks the Google Drive master folder so the next locator does not reset after a redeploy
- Includes a manual locator override

## Folder output example

```text
Photographed Items 2/
├── 1A/
│   ├── 1A-1.jpg
│   ├── 1A-2.jpg
│   └── 1A-3.jpg
├── 1B/
│   └── 1B-1.jpg
└── 1C/
```

## Local setup

```bash
npm install
cp .env.example .env
npm start
```

Open:

```text
http://localhost:3000
```

On your phone, the camera will only work reliably over HTTPS or localhost. For real phone use, deploy it to Render or another HTTPS host.

## Google Drive OAuth setup

This app uses your Google account through OAuth.

1. In Google Cloud, enable the **Google Drive API**.
2. Go to **OAuth consent screen**.
3. Use the existing External/In production OAuth client to avoid the seven-day Testing refresh-token expiration. Add the second service's redirect URI to that client if reauthorizing.
4. Go to **Credentials**.
5. Select the existing **OAuth client ID** (create a new one only if necessary).
6. Choose **Web application**.
7. Add your Render app as an Authorized JavaScript origin:

```text
https://your-render-app.onrender.com
```

8. Add this Authorized redirect URI:

```text
https://your-render-app.onrender.com/oauth2callback
```

9. Copy the client ID and client secret.

## Render environment variables

Add these in Render under your web service's Environment tab:

```env
GOOGLE_DRIVE_MASTER_FOLDER_ID=your-google-drive-folder-id
GOOGLE_CLIENT_ID=your-google-oauth-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-oauth-client-secret
GOOGLE_REDIRECT_URI=https://your-render-app.onrender.com/oauth2callback
GOOGLE_REFRESH_TOKEN=existing-valid-refresh-token
```

Set `GOOGLE_DRIVE_MASTER_FOLDER_ID` to the ID of the dedicated **Photographed Items 2** folder. The server verifies this name; do not point it at the original Photographed Items folder.

## Getting the refresh token

When deploying the second service with the same existing OAuth client and Google account, reuse the existing client ID, client secret and valid refresh token in Render. Do not change the original service. If a new token is needed, register the second service's exact callback URI in Google Cloud and then open:

```text
https://your-render-app.onrender.com/auth/google
```

Sign in with Google. The callback page will show a refresh token. Copy it and add this final Render environment variable:

```env
GOOGLE_REFRESH_TOKEN=the-refresh-token-from-the-callback-page
```

Then redeploy the Render service.

## Deploying from GitHub

1. Use the `capture-2` branch of the existing GitHub repository. Leave `main` untouched.
2. Create a separate Render Node web service named `auction-lot-capture-2`, explicitly deploying the `capture-2` branch.
3. Use `npm install` as the build command.
4. Use `npm start` as the start command.
5. Add the environment variables above in Render.
6. Open the deployed HTTPS URL on your Android phone.
7. Tap browser menu → **Add to Home screen**.

## Important note about persistence

The app stores short-term state in `data/state.json`, but hosted filesystems can reset during redeploys.

To avoid locator resets, the app also scans the Google Drive master folder for existing lot folders and advances to the next unused locator. For best results, always set `GOOGLE_DRIVE_MASTER_FOLDER_ID` in Render.

Use the original service for one photographer and this separate service for the second photographer. Their locator formats are disjoint. This is not a shared multi-device locator reservation system; use one photographer per service.
