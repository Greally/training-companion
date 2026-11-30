# Training Companion PWA — GitHub Pages deployment kit

A mobile-first personal training log. Workout data is stored in the browser on each device (localStorage); there is no backend, account, or cloud sync. The source code can be public without publishing your workout logs, because the logs are not stored in this repository.

## Deploy to GitHub Pages (free for a public repository)

1. Download and unzip this package.
2. On GitHub, create a new repository named `training-companion`. For simplest Pages setup, make it **Public**. Do not add a README, license, or .gitignore during creation.
3. On the new repo page, choose **Add file → Upload files**. Upload the contents of this folder (including the `.github` folder and its workflow) into the repository root. If the `.github` folder is not visible in your file picker, use GitHub's web editor or upload through GitHub Desktop.
4. Commit the upload to the `main` branch.
5. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions** (if not already selected).
6. Open the repository's **Actions** tab. Wait for “Deploy Training Companion to GitHub Pages” to finish with a green check.
7. Your site URL will be shown in the workflow deployment and in **Settings → Pages**. It will usually be `https://YOUR-USERNAME.github.io/training-companion/`.
8. Open that URL on your phone. On iPhone use Safari → Share → **Add to Home Screen**. On Android Chrome use menu → **Install app** / **Add to Home screen**.

## Updating the app

Upload/replace changed files in the repository and commit to `main`. The workflow automatically deploys each push.

## Backup and privacy

- Workout records are local to the browser/device and are not uploaded to GitHub.
- Use the app's Export Backup function regularly; restore from that JSON backup if needed.
- A public repository exposes only app source, not your workout records. Avoid adding personal data to repo files or commit messages.
- GitHub Pages is public website hosting. Do not put sensitive information into the app code or website content.

## Local test

From this folder run `python3 -m http.server 8000` and open `http://localhost:8000`. Service-worker/offline and install features require localhost or HTTPS.
