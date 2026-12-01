# ADVENTIC SERVICE — GitHub Pages Preview

## Upload contents
- `index.html` — application entry point (keep this at the repository root).
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing.

## Publish with GitHub Pages
1. Sign in to GitHub and create a new repository named `adventic-service`.
2. For GitHub Free, choose **Public** if you want to use GitHub Pages. Do not upload customer data, passwords, or backups to the repository.
3. Open the new repository and choose **Add file → Upload files**.
4. Upload `index.html` and `.nojekyll` from this folder (you may also upload this README).
5. Click **Commit changes**.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch **main**, folder **/(root)**, then click **Save**.
9. Wait for the Pages deployment to finish. Return to **Settings → Pages** and click **Visit site**.

## Important limitations — read before operational use
- This package is a clean frontend preview with all demo job cards, demo technicians, demo labour rows, and demo advisors removed.
- It currently saves records in the browser's `localStorage`. That means each browser/device has its own separate data. It does **not** synchronise records between workshop PCs and mobile phones.
- The current `Adv` / `Adv@2027` login is only a client-side screen gate. The credentials can be read from the public HTML source and this is **not secure authentication**.
- GitHub Pages only hosts static files; it does not provide a database or secure login. Do not enter real customer or workshop records yet.
- Before live multi-device operation, connect Supabase Database + Supabase Auth, configure Row Level Security (RLS), and replace the temporary login gate. Do not put a Supabase `service_role` key in this HTML.

## Data storage
The clean version uses a new browser storage key (`adventic_service_live_v1`) so old demo data saved by earlier previews is not loaded.
