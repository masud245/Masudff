MASUD FF TOP UP — GITHUB AUTO PUSH

Repository: https://github.com/masud245/Masudff
Branch: main

WHAT THIS UPDATE DOES
- Admin CMS changes continue to save to Firestore as the live website settings.
- After a successful admin change, Vercel's server-side /api/github-sync endpoint verifies the Firebase ID token.
- Only the verified account masudbd10k@gmail.com can trigger the GitHub commit.
- The current CMS settings are committed to admin-backups/site-config.json.
- An uploaded logo/banner/product image is also committed under admin-backups/images/.
- GitHub token is read only by the serverless function; it is never placed in browser JavaScript.

VERCEL ENVIRONMENT VARIABLES
1. GITHUB_TOKEN = your GitHub fine-grained personal access token
2. GITHUB_OWNER = masud245
3. GITHUB_REPO = Masudff
4. GITHUB_BRANCH = main

GitHub token permissions:
- Repository access: Only select repositories -> Masudff
- Repository permissions -> Contents: Read and write

Do not put the token in index.html, admin.html, app.js, or any public file.
Do not send the token in chat.

DEPLOY STEPS
1. Upload/commit all updated project files to the Masudff repository's main branch.
2. Make sure Vercel is connected to this repository and Production Branch is main.
3. In Vercel -> Project -> Settings -> Environment Variables, add the four variables above for Production (and Preview if needed).
4. Redeploy the latest deployment after adding the variables.
5. Sign in with the verified admin Google account and make a small test change.
6. Check GitHub -> admin-backups/site-config.json and latest commit.

IMPORTANT
- Firestore remains the live source of truth for the storefront. GitHub receives a backup/versioned copy of admin CMS settings and uploaded image files.
- GitHub commits may trigger a Vercel deployment if Git integration is enabled. The live site still reads its current settings from Firestore, so redeploying does not erase them.
- If Firestore save succeeds but GitHub push fails, the admin panel displays an error saying that Firestore saved but GitHub push failed. Check Vercel Function Logs and environment variables.
- The GitHub token must have Contents read/write permission. Never use a token with broader permissions than needed.
