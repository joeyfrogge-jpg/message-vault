# iPhone installation and deployment

## One-time GitHub Pages setup (must be done manually by the repository owner)

The current failure is a GitHub permission issue, not an application build error. GitHub Actions receives `pages: write`, but the connected GitHub integration does not have the repository administration permission required to create the Pages site through the API.

1. Open [Repository Settings → Pages](https://github.com/joeyfrogge-jpg/message-vault/settings/pages).
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save if prompted. This creates/enables the Pages site for this repository.
4. Open [Actions](https://github.com/joeyfrogge-jpg/message-vault/actions).
5. Select **Deploy Message Vault to GitHub Pages** and choose **Run workflow** on branch `main`, or push a new commit after enabling Pages.
6. Wait for the workflow to show a green check.
7. The published site should be https://joeyfrogge-jpg.github.io/message-vault/ . Verify the Pages URL shown in Settings → Pages before relying on it.

## Add to Home Screen

1. Open the verified HTTPS Pages URL in Safari.
2. Tap Share → Add to Home Screen → Add.

## Import a transcript

Tap **Choose File** in Message Vault and select JSON (preferred), CSV, or TXT from Files. Imported contents remain in page memory unless the user exports them. Do not commit private message archives to this public source repository.

## Why the first deployment failed

The workflow can deploy a Pages site once it exists and is configured for GitHub Actions. Attempting to create the Pages site from within the workflow returns `Resource not accessible by integration` for this connected integration. The workflow has therefore been changed to deploy to an already-enabled Pages site. The one-time Pages source selection above is required.
