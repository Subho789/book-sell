# School Book Accounts (Android App + GitHub Actions)

## How to Build Your APK on GitHub

1. **Create a new GitHub repository** (e.g., `school-book-accounts`) and upload all files from this ZIP into the repository root (make sure the `.github/workflows/build-apk.yml` file is included).
2. **Paste your Firebase Config**:
   - Open `index.html` in GitHub (or VS Code).
   - Find `const firebaseConfig = { ... };` near the bottom `<script type="module">` section and replace the placeholder values with your Firebase config from your **Book sell** project.
   - Commit the change.
3. **Authorize the App Domain in Firebase** (for Cloud Sync inside the APK):
   - In Firebase Console, go to **Security -> Authentication -> Settings -> Authorized domains**.
   - Click **Add domain** and add: `appassets.androidplatform.net`
4. **Download your APK**:
   - In your GitHub repo, open the **Actions** tab.
   - Click the latest **Build Android APK** run (it starts automatically on every push).
   - Download **SchoolBookAccounts-APK** from the Artifacts section, unzip it, and install `app-debug.apk` on your Android phone.
