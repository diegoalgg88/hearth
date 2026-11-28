# EAS Configuration — Hearth Mobile App v1.3.5

> **Purpose:** Document the Expo Application Services (EAS) configuration for Hearth mobile app, including profiles, CLI commands, build procedures, and troubleshooting.
> **Date:** 2026-11-28
> **Project:** Hearth (fork: https://github.com/diegoalgg88/hearth)
> **EAS Project:** `@diegoalgg88/hearth` (ID: `98a1e76a-cfef-4683-8ffa-5c616fc67541`)

---

## 🎯 Overview

| Aspect | Details |
|--------|---------|
| **EAS Project** | `@diegoalgg88/hearth` |
| **Project ID** | `98a1e76a-cfef-4683-8ffa-5c616fc67541` |
| **Owner** | `diegoalgg88` |
| **App Identifier** | `com.binary.rewind.hearth` |
| **Platform** | Android (iOS requires Apple Developer account) |
| **Build Tool** | Gradle (via Expo prebuild) |
| **JS Engine** | Hermes |
| **New Architecture** | Enabled (`newArchEnabled: true`) |

---

## 📋 Configuration Files

### `eas.json` — Build Profiles
**Location:** `apps/mobile/eas.json`

```json
{
  "cli": {
    "version": ">= 3.15.1",
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "autoIncrement": false,
      "env": {
        "NODE_ENV": "development"
      },
      "android": {
        "gradleCommand": ":app:assembleDebug"
      },
      "ios": {
        "buildConfiguration": "Debug",
        "simulator": true
      }
    },
    "development:device": {
      "extends": "development",
      "ios": {
        "simulator": false
      }
    },
    "production": {
      "autoIncrement": true,
      "env": {
        "NODE_ENV": "production"
      },
      "android": {
        "buildType": "app-bundle"
      }
    },
    "production:apk": {
      "extends": "production",
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    }
  },
  "submit": {
    "production": {}
  }
}
```

### Profile Comparison

| Profile | Output | Distribution | autoIncrement | Use Case |
|---------|--------|--------------|---------------|----------|
| `development` | `.apk` / `.app` | internal | false | Dev client testing |
| `development:device` | `.apk` / `.ipa` | internal | false | Real device dev testing |
| `production` | `.aab` | store | true | Play Store release |
| `production:apk` | `.apk` | internal | true | Direct install / sideload |

---

## 🛠️ Prerequisites

### Local Environment (Windows)
```powershell
# Node.js 20.x
# pnpm 9.x
corepack enable && corepack prepare pnpm@latest --activate

# EAS CLI
npm install -g eas-cli

# Android SDK (for local builds)
# ANDROID_HOME = C:\Android
# GRADLE_USER_HOME = D:\GradleHome
```

### EAS Authentication
```bash
# Login
eas login
# Email: diegoalgg88@gmail.com
# Password: [stored in keychain]

# Verify
eas whoami
# diegoalgg88
# diegoalgg88@gmail.com
```

### Project Linking
```bash
# Initialize EAS project (run once)
cd apps/mobile
eas project:init --account diegoalgg88 --force --non-interactive
# Creates @diegoalgg88/hearth with ID 98a1e76a-cfef-4683-8ffa-5c616fc67541
```

---

## 📦 Build Commands

### Option A: EAS Cloud Build (Recommended)

```bash
cd apps/mobile

# Development build (dev client, internal distribution)
eas build --platform android --profile development

# Production AAB (Play Store)
eas build --platform android --profile production

# Production APK (direct install / sideload)
eas build --platform android --profile production:apk

# iOS (requires Apple Developer account)
eas build --platform ios --profile production
```

### Option B: Local Gradle Build (Windows fallback)

> **Use when:** EAS cloud fails (e.g., Windows `file://` protocol issue with git clone)

```bash
cd apps/mobile/android

# Clean build
.\gradlew.bat clean assembleRelease

# Output: app/build/outputs/apk/release/app-release.apk (~183 MB)
# Signed with local keystore (hearth-release-key.jks)
```

### Environment Variables for Build

```bash
# Set server URL for the build
HEARTH_APP_LINK_HOST=hearth.example.com eas build --platform android --profile production:apk

# Allow plain HTTP (dev only)
HEARTH_ALLOW_HTTP=1 eas build --platform android --profile development
```

---

## 🔐 Credentials & Signing

### EAS Cloud Credentials (Managed by EAS)

```bash
# View credentials
eas credentials --platform android

# Configure (interactive)
eas credentials:configure-build -p android -e production:apk
# → Generates keystore in EAS cloud
# → Keystore: JKS, auto-generated alias
```

**Current EAS Keystore:**
- Type: JKS
- Alias: `774fbfdd39a30c458afc2fd33bc93e67` (auto-generated)
- Managed entirely by EAS cloud

### Local Gradle Credentials (for local builds)

**Files (Windows):**
| File | Path | Purpose |
|------|------|---------|
| Keystore | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\hearth-release-key.jks` | Release signing |
| Gradle Properties | `C:\Users\DiegoGzz\Documents\Programas\My-Projects\dg-locate\hearth\apps\mobile\android\gradle.properties` | Keystore config |

**gradle.properties:**
```properties
HEARTH_UPLOAD_STORE_FILE=../../hearth-release-key.jks
HEARTH_UPLOAD_STORE_PASSWORD=Sav230911!
HEARTH_UPLOAD_KEY_ALIAS=hearth
HEARTH_UPLOAD_KEY_PASSWORD=Sav230911!
```

**Keystore Details:**
- Algorithm: RSA 2048
- Validity: 10,000 days
- Alias: `hearth`
- Store/Key Password: `Sav230911!`
- DN: `CN=Hearth, OU=Mobile, O=DG-Locate, L=Unknown, ST=Unknown, C=MX`

---

## 📱 App Configuration

### `app.config.ts` — Dynamic Configuration
**Location:** `apps/mobile/app.config.ts`

**Key Features:**
- Dynamic `googleServicesFile` detection (auto-includes if `google-services.json` exists)
- `HEARTH_APP_LINK_HOST` for Android App Links
- `HEARTH_ALLOW_HTTP` for dev builds
- Platform-specific permissions (location, notifications, camera, etc.)
- Expo plugins: location, notifications, image-picker, camera, splash-screen, etc.

**Environment Variables Used:**
| Variable | Purpose |
|----------|---------|
| `HEARTH_APP_LINK_HOST` | Android App Links domain (e.g., `hearth.example.com`) |
| `HEARTH_ALLOW_HTTP` | Allow plain HTTP in dev builds (`1` = yes) |
| `EAS_BUILD_PROFILE` | Auto-set by EAS (`development`, `production`, etc.) |

### `google-services.json` — FCM Push

**Required for:** Firebase Cloud Messaging push notifications

**Setup:**
1. Firebase Console → Project "dg-hearth" → Android app `com.binary.rewind.hearth`
2. Download `google-services.json`
3. Place at: `apps/mobile/google-services.json` (gitignored)
4. `app.config.ts` auto-detects and includes it

**Gradle Plugins Required:**
```gradle
// android/build.gradle
classpath('com.google.gms:google-services:4.6.0')

// android/app/build.gradle
apply plugin: "com.google.gms.google-services"
```

---

## 🚀 Build Procedures

### Production APK (EAS Cloud) — Standard
```bash
cd apps/mobile
eas build --platform android --profile production:apk

# Wait for build (10-30 min)
# Download APK from Expo dashboard or auto-download
```

### Production APK (Local Gradle) — Fallback
```bash
cd apps/mobile/android

# Ensure google-services.json is in place
cp ../google-services.json app/

# Build
.\gradlew.bat clean assembleRelease

# Output
# apps/mobile/android/app/build/outputs/apk/release/app-release.apk
```

### Development Build (Dev Client)
```bash
cd apps/mobile
eas build --platform android --profile development

# Installs Expo Dev Client on device
# Allows live reload, remote debugging
```

### Build with Custom Server URL
```bash
# For self-hosted deployments
HEARTH_APP_LINK_HOST=hearth.yourdomain.com eas build --platform android --profile production:apk

# For local dev with HTTP
HEARTH_ALLOW_HTTP=1 eas build --platform android --profile development
```

---

## 📋 EAS CLI Commands Reference

### Authentication
```bash
eas login                    # Login to Expo account
eas logout                   # Logout
eas whoami                   # Show current user
```

### Project Management
```bash
eas project:init             # Initialize EAS project
eas project:list             # List projects
eas project:info             # Show project details
```

### Build Management
```bash
eas build                    # Start build (interactive profile selection)
eas build --platform android --profile production:apk
eas build --platform ios --profile production
eas build --local            # Local build (experimental, macOS/Linux only)
eas build:list               # List all builds
eas build:info <build-id>    # Show build details
eas build:cancel <build-id>  # Cancel running build
eas build:download <build-id> # Download artifact
```

### Credentials
```bash
eas credentials              # Manage credentials (interactive)
eas credentials --platform android
eas credentials:configure-build -p android -e production:apk
```

### Submit (Play Store)
```bash
eas submit --platform android --profile production
# Requires Play Store service account configured in credentials
```

### Environment & Secrets
```bash
eas env:list                 # List environment variables
eas env:create               # Create env var (plain/sensitive)
eas secret:create            # Create secret
eas secret:list              # List secrets
```

---

## 🐛 Troubleshooting

### Problem: `git clone file://... exited with code 128`

**Cause:** EAS CLI on Windows tries `git clone file:///C:/...` which fails with `file://` protocol.

**Solutions:**
1. **Use local Gradle build** (recommended fallback):
   ```bash
   cd apps/mobile/android && .\gradlew.bat assembleRelease
   ```
2. **Push to GitHub first**, then EAS clones from remote:
   ```bash
   git push origin main
   eas build --platform android --profile production:apk
   ```
3. **Use WSL2** for EAS commands (Linux environment)

### Problem: `Entity Not Authorized` / `Entity Not Found`

**Cause:** EAS project linked to different Expo account than logged-in user.

**Fix:**
```bash
eas logout
eas login
# Login as diegoalgg88@gmail.com
eas project:init --account diegoalgg88 --force --non-interactive
# Re-links project to correct account
```

### Problem: `google-services.json` not found

**Fix:**
```bash
# Ensure file exists at apps/mobile/google-services.json
ls apps/mobile/google-services.json

# For local Gradle build, copy to android/app/
cp apps/mobile/google-services.json apps/mobile/android/app/
```

### Problem: Keystore not found (local build)

**Error:** `Keystore file '.../hearth-release-key.jks' not found`

**Fix:**
```bash
# Verify keystore exists
ls apps/mobile/hearth-release-key.jks

# Verify gradle.properties has correct path
grep HEARTH_UPLOAD_STORE_FILE apps/mobile/android/gradle.properties
# Should be: HEARTH_UPLOAD_STORE_FILE=../../hearth-release-key.jks
```

### Problem: Build hangs / times out

**Fixes:**
```bash
# Increase timeout
eas build --platform android --profile production:apk --wait

# Clear cache
eas build --platform android --profile production:apk --clear-cache

# Check build logs
eas build:list
eas build:info <build-id>
eas build:logs <build-id>
```

### Problem: Version code not incrementing

**Fix:** Ensure `autoIncrement: true` in `eas.json` for production profile.

---

## 📋 Verification Checklist

### Pre-Build
- [ ] `eas whoami` → `diegoalgg88`
- [ ] `google-services.json` at `apps/mobile/google-services.json`
- [ ] `hearth-release-key.jks` at `apps/mobile/hearth-release-key.jks`
- [ ] `gradle.properties` has correct keystore path
- [ ] `.env` / `HEARTH_APP_LINK_HOST` set if custom domain

### Post-Build
- [ ] APK/AAB downloaded successfully
- [ ] `eas build:info <id>` shows `status: "finished"`
- [ ] APK installs on test device: `adb install app-release.apk`
- [ ] App launches, connects to server
- [ ] Push notifications work (ntfy/FCM)

---

## 📁 File Inventory

| File | Path | Purpose |
|------|------|---------|
| `eas.json` | `apps/mobile/eas.json` | Build profiles & config |
| `app.config.ts` | `apps/mobile/app.config.ts` | Dynamic app config |
| `google-services.json` | `apps/mobile/google-services.json` | FCM config (gitignored) |
| `hearth-release-key.jks` | `apps/mobile/hearth-release-key.jks` | Local signing keystore |
| `gradle.properties` | `apps/mobile/android/gradle.properties` | Local build credentials |
| `AGENTS.md` | `AGENTS.md` | Agent rules reference |

---

## 🔗 Related Documentation

| Doc | Path |
|-----|------|
| Installation Guide | `INSTALLATION_DOCUMENTATION.md` |
| Cloudflare Tunnel | `CLOUDFLARE_CONFIGURATION.md` |
| AGENTS Rules | `AGENTS.md` |
| Self-Hosting Analysis | `SELF_HOSTING_ANALYSIS.md` |

---

## 📚 References

| Resource | URL |
|----------|-----|
| EAS Build Docs | https://docs.expo.dev/build/introduction/ |
| EAS CLI Reference | https://docs.expo.dev/eas-cli/ |
| Expo Config | https://docs.expo.dev/versions/latest/config/app/ |
| Android App Signing | https://developer.android.com/studio/publish/app-signing |
| FCM Setup | https://firebase.google.com/docs/cloud-messaging/android/client |

---

*Generated: 2026-11-28 | For Hearth mobile app EAS deployment*