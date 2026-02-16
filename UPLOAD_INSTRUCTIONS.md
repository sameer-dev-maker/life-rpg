# 📱 LifeRPG - GitHub Upload Instructions

## 🚀 How to Upload and Build APK

Follow these steps to upload your project to GitHub and automatically build the APK:

### Step 1: Create a New GitHub Repository

1. Go to [GitHub.com](https://github.com) and log in
2. Click the **"+"** button in the top-right corner
3. Select **"New repository"**
4. Fill in the details:
   - **Repository name**: `liferpg` (or any name you prefer)
   - **Description**: "LifeRPG - Gamify Your Life"
   - **Visibility**: Choose Public or Private
   - ⚠️ **IMPORTANT**: Do NOT initialize with README, .gitignore, or license
5. Click **"Create repository"**

### Step 2: Upload Your Files

1. On the repository page, you'll see a section that says **"uploading an existing file"**
2. Click on **"uploading an existing file"** link
3. **Drag and drop ALL files and folders** from this `liferpg-github-upload` folder
   - Make sure to include the `.github` folder (it contains the build workflow)
   - Make sure to include the `android` folder
4. Scroll down and click **"Commit changes"**

### Step 3: Wait for APK to Build

1. After uploading, go to the **"Actions"** tab in your repository
2. You should see a workflow running called **"Android Build"**
3. Wait for it to complete (usually takes 3-5 minutes)
4. ✅ When it shows a green checkmark, the build is complete!

### Step 4: Download Your APK

1. Click on the completed workflow run
2. Scroll down to the **"Artifacts"** section
3. Download **"app-debug"**
4. Extract the ZIP file
5. You'll find **`app-debug.apk`** inside!

### Step 5: Install on Your Phone

1. Transfer the `app-debug.apk` to your Android phone
2. Enable **"Install from Unknown Sources"** in your phone settings
3. Open the APK file and install
4. Enjoy your LifeRPG app! 🎮

---

## 📁 What's Included in This Folder

- ✅ Source code (index.tsx, index.html, index.css)
- ✅ Configuration files (package.json, capacitor.config.ts, vite.config.ts)
- ✅ Android project files (android folder with Gradle setup)
- ✅ GitHub Actions workflow (.github/workflows/android-build.yml)
- ✅ All necessary dependencies configuration

---

## 🔧 Troubleshooting

**If the build fails:**
1. Check the Actions tab for error messages
2. Make sure all files were uploaded correctly
3. Verify the `.github/workflows/android-build.yml` file is present

**If you need to update the app:**
1. Make changes to your local files
2. Go to your repository on GitHub
3. Click "Add file" → "Upload files"
4. Upload the changed files
5. The build will run automatically again

---

## 📞 Need Help?

If you encounter any issues, check the Actions tab logs for detailed error messages.

---

**Built with:** React + Vite + Capacitor + Tailwind CSS
