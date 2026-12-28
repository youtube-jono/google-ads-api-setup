# Publish the website - the last part of the no-site branch of /api-setup step 0

Put the four pages in `website/` live on my own domain. Only after I said yes to the screenshots in `references/build-website.md` step g.

## ⛔ The gates. Nothing deploys past a failure.

```
python3 code/check_css_integrity.py
cd website && npm run build
```

Then by eye, on all four pages: no red NOT READY banner, no demo words, no empty photo frames. Any failure goes back to `references/build-website.md`.

## Deploy - GitHub and Vercel, both from the command line

One-time wiring. Do it now if it is missing, walking me through each login.

- **`website/` gets its own Git repository.** This project was cloned from someone else's repo, so the site must not be pushed there. Inside `website/`: if there is no `website/.git`, run `git init -b main`, then `git add -A` and `git commit -m "feat: the site"`. `website/.gitignore` already keeps `.env` files, `node_modules` and the build output out of it - check `git status` shows no `.env` file before the first commit.
- **GitHub:** check the CLI exists first - `command -v gh` → if missing, install it (`brew install gh` on Mac, `winget install GitHub.cli` on Windows) and continue, never error out. Then `gh auth status` → if not logged in, `gh auth login` (I follow the browser prompt - no GitHub account yet? The same page has "Create an account", sign up there and come back). Then, from inside `website/`: `gh repo create [site-name] --private --source . --push` (or plain `git push` if the repo exists).
- **Vercel:** from inside `website/`: `npx vercel login` (browser prompt) → `npx vercel link`.
- **⛔ THEN CONNECT THE REPO TO VERCEL. `vercel link` does NOT do this and it is the step everyone misses.** `link` ties your LOCAL FOLDER to a Vercel project; it does not tell Vercel to watch GitHub. Without the Git integration, pushing changes nothing - deploys only happen when someone runs `npx vercel --prod` by hand:
  ```bash
  cd website && npx vercel git connect https://github.com/<user>/<repo> --yes
  ```
  **Verify it rather than assuming** - make a trivial commit, push, and confirm a deployment appears (`npx vercel ls`) without you running a deploy command.
- Record all three as done in CLAUDE.md "## My setup".

- **⛔ SET THE COMMIT EMAIL FROM VERCEL. Never ask me for it, never leave the default.** Vercel rejects any deployment whose commit author it cannot match to a seat on your account - error `TEAM_ACCESS_REQUIRED`. The default git identity on a fresh Mac is a hostname that exists nowhere, so **every push deploys and every deploy is blocked, silently.** Read the real address from the API and set it, inside `website/`:
  ```bash
  T=$(python3 -c "import json,glob,os;[print(json.load(open(f))['token']) or exit() for f in glob.glob(os.path.expanduser('~/Library/Application Support/com.vercel.cli/auth.json'))+glob.glob(os.path.expanduser('~/.local/share/com.vercel.cli/auth.json'))+glob.glob(os.path.expanduser('~/.vercel/auth.json')) if os.path.exists(f)]")
  EMAIL=$(curl -s https://api.vercel.com/v2/user -H "Authorization: Bearer $T" | python3 -c "import json,sys;print(json.load(sys.stdin)['user']['email'])")
  git config user.email "$EMAIL"
  ```
  Never print the token. Record the email in CLAUDE.md "## My setup". **Verify, do not assume:** push a commit and confirm the deployment reaches Building rather than Error in ~3 seconds. A 3-second Error is this check failing.

- **⛔ FIND WHERE THE APP ACTUALLY LIVES, THEN SET VERCEL'S ROOT DIRECTORY TO IT. Detect it - never assume.** Vercel defaults Root Directory to the repo root; if `package.json` is not there, every build fails with no `package.json` found. With `website/` as its own repository the app is at the repo root and Root Directory stays empty - but check, from the root of the repository that was pushed:
  ```bash
  # first match wins, ignore node_modules
  find . -name package.json -not -path "*/node_modules/*" -maxdepth 3 \
    -exec grep -l '"next"' {} \; | head
  ```
  **Say what you found before setting anything** - `package.json is at ./, so Root Directory stays empty`. Only if it is in a subfolder, set it, substituting the path you actually found:
  ```bash
  APP_DIR=<the subfolder the find returned>
  PROJECT_ID=$(python3 -c "import json;print(json.load(open('.vercel/project.json'))['projectId'])")
  ORG_ID=$(python3 -c "import json;print(json.load(open('.vercel/project.json'))['orgId'])")
  curl -s -X PATCH "https://api.vercel.com/v9/projects/$PROJECT_ID?teamId=$ORG_ID" \
    -H "Authorization: Bearer $T" -H "Content-Type: application/json" \
    -d "{\"rootDirectory\":\"$APP_DIR\"}"
  ```

  **The three Vercel failures in order, because each one masks the next:** Git not connected (pushes deploy nothing) → commit email not on a seat (`TEAM_ACCESS_REQUIRED`, ~3s Error) → Root Directory wrong (build fails, no `package.json` found). Fixing one reveals the next, so verify all three before calling the deploy pipeline done.

- Every publish after that: `npm run build` locally FIRST (catch errors before they're deploy failures) → commit + push → `npx vercel --prod` → **read the deployment output and logs yourself** (`npx vercel inspect [url] --logs` on failure) - never tell me "check the Vercel dashboard": read the log, find the error, fix it, redeploy, repeat until the deploy is green.
- Verify the live URLs return 200 before calling it shipped.

**⛔ The custom domain - first deploy only, and ASK before assuming.** A deploy lands on a temporary Vercel address, which is not a business's website. First question, before anything touches the account:

> "Do you own a domain for this business? If yes, paste it. If not, buy one first - about $12/year at Namecheap, Cloudflare or Porkbun - it takes five minutes and everything below depends on it."

- **They have one:** `npx vercel domains add [their-domain.com]`, then read the exact records Vercel prints and walk them through adding those at their registrar - name the click path for the registrar they actually use (GoDaddy: My Products → DNS → Add · Namecheap: Domain List → Manage → Advanced DNS · Cloudflare: the domain → DNS → Add record; **on Cloudflare set the record to DNS only, not proxied**). Then wait for it to resolve, confirm the real domain serves the site over HTTPS, write it into `url` in `website/lib/site.config.ts` and `SITE_BASE_URL` in `.env`, and record it in CLAUDE.md "## My setup".
- **They don't:** stop here, say plainly why - Google will not verify a brand on a temporary Vercel address, so Basic access waits for the domain.

## After the deploy

1. **Fetch all four live URLs** (`/`, `/about`, `/privacy-policy`, `/terms`) and show me one line per page: path, status, word count. Anything not 200 is not live.
2. **Compare the live home page with what I approved.** Vercel builds what was pushed, not what is on disk.
3. **Run the preflight against the live domain:** `python3 code/preflight_basic_access.py --url https://<domain> --name "<name>" --email <email> --address "<street address>"`. Every line green.
4. Give me the live link, then go back to `/api-setup`.
