# Delete Account Page (Asiewie Services)

Minimal static page you can deploy to Vercel that posts to your delete-account endpoint.

## 1) Set your real endpoint

This repo is designed for Google Play’s “web link resource” requirement for account deletion requests.

The public web page lets users request deletion via email to `support@asiewieservices.com`, so users can
request deletion even if they’ve uninstalled the app.

The same deployed URL also includes a **Privacy policy** section you can use for the Play Console privacy
policy link.

## 2) Create a remote GitHub repo (recommended)

From this folder:

```bash
gh auth login
gh repo create asiewie-delete-account --public --source . --remote origin --push
```

If you want it private, swap `--public` for `--private`.

## 3) Deploy to Vercel (no CLI required)

1. Go to Vercel and create a **New Project**
2. Import this repo from GitHub (or upload the folder)
3. Framework preset: **Other**
4. Deploy

## 4) Deploy via Vercel CLI (optional)

If you prefer the CLI:

```bash
vercel
```

Then follow the prompts.
