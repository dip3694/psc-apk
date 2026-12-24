BUILD THE ANDROID APK ON GITHUB
1. github.com > New repository > name: psc-apk > Public > Create.
2. "uploading an existing file": drag everything from this folder (www, assets, .github, package.json, capacitor.config.json, .gitignore) > Commit.
   If the hidden .github folder is skipped: Add file > Create new file > name it  .github/workflows/build-apk.yml  and paste the text of build-apk.yml.
3. Open the Actions tab > "Build Android APK" > Run workflow. Wait 5-8 minutes.
4. Open the finished run > Artifacts > PSC-App-APK > download, unzip, send app-debug.apk to the phone and install.
