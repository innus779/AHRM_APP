AHRM mobile cloud-build project

IMPORTANT: This is a starter/demo APK project, not a production-ready delivery system.
The sample product prices are placeholders. Orders are stored only on the same phone in local browser storage. They are NOT sent to the shop or synced across devices. UPI is only a payment-method choice; no payment is collected or verified. Admin area is a demo only and is not protected by secure server authentication.

BUILD APK USING ONLY YOUR PHONE (GitHub Actions):
1. Download this ZIP to your phone and extract it using My Files > Downloads > ZIP > Extract.
2. Sign in or create a free account at https://github.com/ using Chrome.
3. In GitHub, create a new repository named ahrm-android. Keep it Private if you prefer.
4. Upload the CONTENTS of the extracted AHRM_mobile_build folder to the repository root. Make sure the .github/workflows/build-apk.yml file is included. In GitHub mobile web, enable Desktop site if needed to upload folders/files. If hidden files are not shown, upload the .github/workflows/build-apk.yml separately by creating the folders .github and workflows in the repository.
5. Open the repository > Actions tab. Select “Build AHRM APK” > Run workflow > Run workflow.
6. Wait for the workflow to finish with a green check. Open that workflow run, scroll to Artifacts, and download AHRM-debug-APK.
7. Extract the downloaded artifact ZIP. Tap app-debug.apk and allow installation from this source if Android asks. Only install your own APK from your own GitHub repository.

If GitHub asks for permissions or the build fails, do not share passwords or secret keys. Send a screenshot of the error (hide email/account details).
