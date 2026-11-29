# Engineering & Research Project Portfolio

A static portfolio hosted by GitHub Pages. Visitors can view projects, inspect files, run supported Python/JavaScript/HTML code in their own browser, and view supported CAD files. The owner signs in on the website to upload new projects.

## How owner-only uploads work

- GitHub Pages serves the public website. It does not provide a writable server or upload API.
- Supabase Auth provides the email-and-password owner login.
- Supabase Database stores project descriptions and file metadata.
- Supabase Storage stores uploaded project files.
- Supabase Row Level Security (RLS) policies allow writes only from one exact Supabase user ID. Public sign-ups must be disabled.
- The website only reveals the **Add project** button after that owner account signs in. The database and storage policies enforce the restriction independently of the interface.

The website uses a Supabase **publishable** key in the browser. This key is public by design. Never place a Supabase secret key or legacy service-role key in this repository.

## Files in this project

- `index.html` — website structure
- `styles.css` — visual design and responsive layout
- `app.js` — project library, authentication, file upload, code runner and viewer integration
- `cad-viewer.js` — Three.js CAD viewer
- `python-worker.js` — isolated browser-based Python runner
- `config.js` — public Supabase URL, publishable key and owner user ID
- `supabase/schema.sql` — database, bucket and owner-only security policies
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing

---

# Step-by-step setup

## Part A — Create the GitHub Pages website

1. Download and extract `project_portfolio.zip` on your computer.
2. Open the extracted `project_portfolio` folder. You should see `index.html`, `styles.css`, `app.js`, `cad-viewer.js`, `python-worker.js`, `config.js`, `.nojekyll`, `README.md` and the `supabase` folder. **Upload the contents of this folder, not the outer folder itself.**
3. Sign in to GitHub and create a new repository named `project-archive` (or another name you prefer). For a public portfolio on the GitHub Free plan, make the repository **Public**. Do not upload private documents, passwords, API secrets or confidential research data.
4. Open the new repository. Choose **Add file → Upload files**. Drag all the files and the `supabase` folder from inside the extracted `project_portfolio` folder into the upload area.
5. Scroll down and select **Commit changes**. The root of your repository should contain `index.html` directly; it should not be inside another `project_portfolio` folder.
6. In the repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Select branch `main` and folder `/(root)`, then click **Save**.
7. GitHub will show the published site address on the Pages settings screen. It normally has this form: `https://YOUR-GITHUB-NAME.github.io/project-archive/`. Keep this address for the Supabase redirect configuration in Part B.

GitHub Pages publishes the selected branch and folder when changes are pushed. GitHub's official guide is here: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Part B — Create the private owner login and cloud storage

### 1. Create a Supabase project

1. Go to https://supabase.com/ and create an account or sign in.
2. Choose **New project**. Give it a name such as `project-archive`.
3. Choose a strong database password and save it in your password manager. This database password is not the password used in the website owner login.
4. Wait for the project to finish provisioning.

### 2. Set the GitHub Pages URL in Supabase

1. In Supabase, open **Authentication → URL Configuration**.
2. Set **Site URL** to the exact GitHub Pages URL from Part A, step 7 (for example, `https://YOUR-GITHUB-NAME.github.io/project-archive/`).
3. Add that same URL to **Redirect URLs** and save. This ensures invitation/confirmation links return to your portfolio site.

### 3. Create your one owner account

1. In the Supabase project dashboard, open **Authentication → Users**.
2. Choose **Add user → Send invitation** and enter the email address you will use as the portfolio owner.
3. Open the invitation email and follow the link. Supabase confirms the invitation and redirects to your GitHub Pages website. **With this updated website build, the page should automatically open a `Set your password` dialog.** Enter and confirm a strong password (at least 10 characters) and save it. This becomes the password for the Owner sign in form.
4. If you clicked the invitation link before installing this updated build, Supabase may already have saved an authenticated session in that browser. Open the updated website in the same browser. If you are signed in as the configured owner, a **Set password** button will appear beside the sign-out control; click it to create your password. If you are not signed in, ask Supabase to send a fresh invitation.
5. Return to **Authentication → Users**. Find the owner account and copy its **UID** (a UUID such as `123e4567-e89b-12d3-a456-426614174000`). This is the exact account identifier that the security rules will authorize. Do not use the email address in place of this UID.

Supabase documents dashboard invitations here: https://supabase.com/docs/guides/auth/users

### 4. Turn off public registration

1. In Supabase, open **Authentication → Settings** (the general Auth configuration page; wording may vary slightly).
2. Find **Allow new users to sign up** and switch it **off**.
3. Turn off anonymous sign-ins as well, if enabled.
4. Save the settings.

This prevents visitors from creating accounts through your app. Existing users can still sign in. You can still manage/invite users from the Supabase dashboard as an administrator. Supabase's documentation explains this setting: https://supabase.com/docs/guides/auth/general-configuration

### 5. Add the owner-only database and Storage policies

1. In the extracted website folder, open `supabase/schema.sql` in a text editor.
2. Find every occurrence of `YOUR_OWNER_USER_UUID`.
3. Replace it with the UID you copied in Part B, step 2. Keep the single quotes around the UID. Do not remove the `::uuid` cast.
4. In Supabase, open **SQL Editor → New query**.
5. Paste the entire edited `schema.sql` file into the query editor and click **Run**.
6. Check that the query finishes without errors. It creates the `projects` table and the public `project-files` Storage bucket. Public visitors may read the project catalogue and download files; only your owner UID can insert/update/delete project records or upload/update/delete Storage objects.

The restriction is enforced by database and Storage RLS policies, not just by hiding buttons in the page. Supabase explains table RLS here: https://supabase.com/docs/guides/database/postgres/row-level-security and Storage policies here: https://supabase.com/docs/guides/storage/security/access-control

### 6. Copy the Supabase project URL and publishable key

1. In Supabase, open **Connect** or **Project Settings → API Keys**.
2. Copy the **Project URL**.
3. Copy the **Publishable key** (it starts with `sb_publishable_`). If the project only shows the older `anon` key, that legacy public key also works, but prefer the publishable key for a new setup.
4. Never copy the **Secret key** (`sb_secret_...`) or legacy `service_role` key into the website. Those keys bypass RLS and must stay server-side.

Supabase key guidance: https://supabase.com/docs/guides/getting-started/api-keys

### 7. Add the public Supabase configuration to the website

1. Open `config.js` in the website folder.
2. Fill in the three values exactly as shown below. Do not include angle brackets or extra spaces.

```js
window.PORTFOLIO_CONFIG = {
  supabaseUrl: "https://YOUR_PROJECT_REF.supabase.co",
  supabasePublishableKey: "sb_publishable_YOUR_PUBLIC_KEY",
  ownerUserId: "YOUR_OWNER_USER_UUID"
};
```

3. Save `config.js`. The publishable key and owner UID are public identifiers; the actual permission checks happen in Supabase. **Do not add any secret/service-role key.**

### 8. Publish the configuration

1. Return to your GitHub repository.
2. Choose **Add file → Upload files** (or open `config.js` and use the edit/pencil option).
3. Replace the existing `config.js` with the edited version from your computer.
4. Commit the change to `main`. GitHub Pages will redeploy automatically.
5. Open the public site and refresh. The status should change from **SETUP REQUIRED** to **PUBLIC PROJECT ARCHIVE**.

---

# How to upload a project after setup

1. Open your public GitHub Pages website.
2. Click **Owner sign in** in the top-right corner.
3. Enter the owner email address and password you set up in Supabase.
4. After successful owner authentication, the **Add project** button appears.
5. Click **Add project**. Enter a title, category, status, summary, description and tags.
6. Select the files you want attached to that project.
7. Click **Save project**. The project information is saved in the Supabase database and its files are uploaded to Supabase Storage. The public project card should appear after saving.
8. To remove a published project, open it while signed in as the owner and use **Delete project**.
9. Click **Sign out** when finished.

You do not need to edit the GitHub repository every time you add a project. GitHub hosts the website code; Supabase stores the project entries and uploaded files.

## Owner-only security checklist

- [ ] Public sign-ups disabled in Supabase Auth.
- [ ] Anonymous sign-ins disabled.
- [ ] The SQL policies contain your exact Supabase owner UID.
- [ ] `config.js` contains only the Project URL, publishable key and owner UID.
- [ ] No `sb_secret_...` or `service_role` key is present anywhere in the GitHub repository.
- [ ] You use a unique, strong password; enable MFA for the Supabase account if available.
- [ ] Test in a private/incognito browser: visitors should see projects but not the **Add project** button.
- [ ] Sign in as the owner: the **Add project** button should appear.

**Important:** a publishable key and the owner UID are visible to visitors, which is normal for a browser app. Security comes from the server-side RLS rules and the fact that public sign-up is disabled. Anyone who gets the owner password or access to the owner email account could sign in as you, so protect both.

## Features and file compatibility

- Python `.py`: runs in Pyodide inside a Web Worker, on the visitor's computer. NumPy and compatible packages can be installed/loaded; Matplotlib figures are shown in the page.
- JavaScript `.js` / `.mjs`: runs in a sandboxed iframe.
- HTML `.html`: previewed in a sandboxed iframe. The standalone preview blocks external network resources.
- CAD viewing: `.stl`, `.obj`, `.ply`, `.3mf`, `.glb` and `.gltf`. A self-contained `.glb` is recommended. STEP/STP should be exported from Onshape or another CAD system to STL or GLB first.
- Documentation/data: `.pdf`, `.md`, `.txt`, `.json`, `.csv`, `.tsv`, `.ipynb` and common image files can be attached. Some formats are downloadable or text-preview only.
- Maximum size in this starter build: 30 MB per file.

Code is executed on each visitor's own computer, not on a trusted server. Browser sandboxing is not a guarantee that arbitrary code is safe. Upload only code you have reviewed and are comfortable making public. Uploaded project files are publicly readable in this configuration.

## Local testing

Run a local static server from this folder (ES modules and Workers may not work from `file://`):

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. For cloud sign-in testing, add `http://localhost:8000` to Supabase **Redirect URLs**. Do not enable local-preview uploads on the public deployment.


## Invitation link troubleshooting

- Supabase redirects an invitation to the configured Site URL unless a permitted Redirect URL is supplied. Set the Site URL to the exact GitHub Pages URL, including the repository path, for example `https://YOUR-GITHUB-NAME.github.io/project-archive/`. Add that exact URL to Redirect URLs as well. The password-recovery flow also uses this URL, so it must be on the allowed list.
- Keep the Supabase **Invite user** email template using `{{ .ConfirmationURL }}` for its invitation link. Do not replace it with a hard-coded link to the website homepage; the confirmation URL carries the one-time invitation verification token.
- After confirmation, this build detects the Supabase `type=invite` callback, waits for the authenticated session, verifies that the session belongs to the configured owner UID, and opens the password-creation form. It then calls `auth.updateUser({ password })` and removes authentication tokens from the browser address bar.
- If you clicked the invitation while the older website build was deployed, the link may already have created a session without a password form. Use the **Set password** button that appears when the owner session is active. If that session is no longer available, open **Owner sign in**, enter your owner email, and choose **Forgot password?**. The site sends a password-recovery email; its callback opens the same secure password form.
- Never share the full invitation URL, browser address bar, access token, refresh token, or one-time verification token with anyone. Treat them like passwords.
