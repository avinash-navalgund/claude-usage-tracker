# Classroots Claude (usage tracker)

A one-page site, hosted on GitHub Pages, where each team member logs the percentage of their Claude usage limit already used today. Data is stored in Firebase (Firestore), and sign-in is through Firebase Authentication.

## One-time setup

### 1. Firebase (in the Google account you want to host it in)
1. Go to https://console.firebase.google.com and click **Add project**. Name it something like `claude-usage`. You can turn Google Analytics off.
2. **Build → Authentication → Get started**. On the **Sign-in method** tab, turn on:
   - **Google**
   - **Email/Password**, for people whose email isn't a Google account.
3. **Build → Firestore Database → Create database**. Pick a location near you and start in **production mode**.
4. In Firestore, open the **Rules** tab, replace everything with the contents of `firestore.rules`, and click **Publish**.
5. Go to **Project settings** (gear icon) → **Your apps** → the **Web** icon `</>`. Register the app (no hosting needed) and copy the `firebaseConfig` values.
6. In `index.html`, paste those values into `firebaseConfig` near the top of the script.

### 2. GitHub Pages
1. Create a **public** repo, for example `claude-usage-tracker`, and upload `index.html` (the `README.md` is optional).
2. Go to **Settings → Pages**. Under **Source**, pick **Deploy from a branch**, then **main** and **/ (root)**, and click **Save**.
3. After about a minute, the site is live at `https://<your-github-username>.github.io/claude-usage-tracker/`.

### 3. Allow the site to sign in
In Firebase: **Authentication → Settings → Authorized domains → Add domain**, then add `<your-github-username>.github.io`.

### 4. Add the team
Open the site and sign in as the admin (`avinash@classrootsedu.com`). Under **Team accounts**, click **Add many at once**, paste the team's emails one per line, and click **Add all**.

## Changing the admin
The admin email appears in two places, and both must match:
- `ADMINS` in `index.html`
- the list in `isAdmin()` in `firestore.rules`. Publish the rules again after changing it.

## Notes
- The Firebase config in `index.html` is safe to have in a public repo. Access is controlled by `firestore.rules`.
- Each person can enter only their own row, the one matching the email they signed in with, and can change their own saved values for today or earlier days. Nobody can edit someone else's row; only the admin can change other rows or clear values. Each entry records who saved it (`by`).
- **This week** is a calendar. Each person enters the % of their weekly limit used on each day, Monday to Saturday. Each day's box opens on that day. The ring shows what's left this week: 100% minus what's been used so far. Use Previous and Next to see past weeks.
- **Dashboard** shows the team's week at a glance. A big ring shows the team's average use, and there's a ring per person with Monday-to-Saturday bars, sorted so the people with the most left come first.
- **Billing** is visible only to the admin. Enter each account's invoice date and plan or amount, and it shows the next monthly invoice, soonest first.
- **Weekly limit:** each person sets the day, and optionally the time, their Claude weekly limit resets. It's set once and then locked, and the admin can change it. Accounts are listed by soonest reset.
