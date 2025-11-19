# Getting Started with Orbit

**⏱️ Time to complete:** 30-60 minutes
**🎯 Goal:** Get Orbit running on your machine
**📅 Updated:** November 19, 2025
**✅ Status:** Current for all versions as of Nov 2025

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Running the Project](#running-the-project)
4. [Verification](#verification)
5. [Common Issues](#common-issues)
6. [Next Steps](#next-steps)

---

## Prerequisites

### Required Software

#### 1. Bun (Package Manager & Runtime)

**What it is:** ✅ **CURRENT (Nov 2025)** - Bun is a fast, all-in-one JavaScript runtime (3-5x faster than npm/yarn)

**Install:**
```bash
# macOS/Linux
curl -fsSL https://bun.sh/install | bash

# Or with Homebrew (macOS)
brew install oven-sh/bun/bun

# Verify installation
bun --version  # Should show 1.3.x or higher
```

**Official docs:** https://bun.sh/docs/installation

🧠 **Mental Model:** Think of Bun as npm + Node.js + webpack combined into one blazing-fast tool.

#### 2. Node.js (for Backend)

**Required version:** Node.js 20+ (project uses Node 20)
**Recommended:** Node.js 22 LTS (Active LTS as of Nov 2025)

**Install:**
```bash
# Using nvm (recommended)
nvm install 22
nvm use 22

# Or download from: https://nodejs.org/
```

**Verify:**
```bash
node --version  # Should show v20.x or v22.x
```

⚠️ **Note:** The backend package specifies Node 20, but Node 22 is fully compatible and recommended for new setups.

#### 3. Git

**Install:**
```bash
# macOS
brew install git

# Ubuntu/Debian
sudo apt-get install git

# Verify
git --version
```

#### 4. Code Editor

**Recommended:** VS Code with extensions:
- ESLint
- Prettier
- TypeScript and JavaScript Language Features (built-in)
- React Native Tools (optional but helpful)

### Optional but Helpful

#### Expo Go App (for mobile testing)

Download from:
- **iOS:** App Store → "Expo Go"
- **Android:** Play Store → "Expo Go"

🧠 **Mental Model:** Expo Go is like a web browser for React Native apps. You can test your app without building native code.

#### Firebase CLI (for backend development)

```bash
npm install -g firebase-tools

# Verify
firebase --version
```

#### Watchman (for better file watching on macOS/Linux)

```bash
# macOS
brew install watchman

# Linux
# See: https://facebook.github.io/watchman/docs/install
```

---

## Installation

### Step 1: Clone the Repository

```bash
# Clone the repo
git clone https://github.com/andymatuschak/orbit.git

# Navigate to the directory
cd orbit

# Check that you're in the right place
ls -la
# You should see: packages/, package.json, bun.lockb, etc.
```

### Step 2: Install Dependencies

```bash
# Install all dependencies using Bun
bun install

# This will:
# - Install root dependencies
# - Install dependencies for all packages in the monorepo
# - Link workspace packages together
# - Take 1-3 minutes depending on your internet connection
```

**What's happening:**
- Bun reads `package.json` and `workspaces` configuration
- It installs dependencies for 15+ packages in the monorepo
- Creates symlinks between packages (e.g., `@withorbit/core` → `packages/core`)

✅ **Success looks like:**
```
✓ Installed 1234 packages in 45s
```

❌ **Common errors:** See [Common Issues](#common-issues) section below

### Step 3: Build All Packages

```bash
# Build TypeScript for all packages
bun run build

# This will:
# - Compile TypeScript → JavaScript
# - Generate type definitions (.d.ts files)
# - Output to each package's dist/ directory
# - Take 30-90 seconds
```

**What's happening:**
- TypeScript compiler (`tsc`) runs for each package
- Files in `src/` → compiled to `dist/`
- Type checking runs (you'll see any TypeScript errors)

✅ **Success looks like:**
```
✓ Built @withorbit/core
✓ Built @withorbit/ui
✓ Built @withorbit/app
... (15+ packages)
```

💡 **Tip:** Run `bun run watch` to continuously rebuild on file changes during development.

### Step 4: Verify Installation

```bash
# Run all tests to verify everything works
bun run test

# This will:
# - Run Jest test suites for all packages
# - Take 1-2 minutes
# - Show test results for each package
```

✅ **Success:** All tests pass (some packages might have 0 tests - that's okay)

---

## Running the Project

Orbit is a monorepo with multiple runnable parts. Here's how to run each:

### Option 1: Mobile App (React Native + Expo)

**Recommended for:** Frontend developers, UI work

```bash
# Navigate to the app package
cd packages/app

# Start Expo development server
bun start

# Or use these shortcuts:
bun run ios      # Open iOS simulator
bun run android  # Open Android emulator
bun run web      # Open in web browser
```

**What happens:**
1. Metro bundler starts (similar to webpack)
2. QR code appears in terminal
3. Scan with Expo Go app (mobile) or press `w` for web

**Expo DevTools:**
- Press `m` to open menu
- Press `r` to reload
- Press `j` to open debugger

🌉 **Bridge from React:** Expo is like `create-react-app` but for React Native. The dev server is like webpack-dev-server.

### Option 2: Backend (Firebase Functions)

**Recommended for:** Backend developers, API work

```bash
# Navigate to backend package
cd packages/backend

# Start Firebase emulators
bun run dev

# This starts:
# - Functions emulator (localhost:5001)
# - Firestore emulator (localhost:8080)
# - Firebase UI (localhost:4000)
```

**What happens:**
1. Firebase emulators start locally
2. Sample data loads from `emulator-data/`
3. Functions are served at http://localhost:5001

**Emulator UI:** http://localhost:4000
- View Firestore data
- Trigger functions manually
- See logs and requests

💡 **Tip:** The backend uses local emulators - no need for a real Firebase project for development!

### Option 3: Web Component (Storybook)

**Recommended for:** Component development, visual testing

```bash
# Navigate to UI package
cd packages/ui

# Start Storybook
bun run storybook

# Opens at http://localhost:6006
```

**What happens:**
1. Storybook dev server starts
2. Component library opens in browser
3. Live reload on changes

🌉 **Bridge from React:** Storybook is like a component playground. Each `.stories.tsx` file creates an interactive demo.

### Option 4: Run Everything

**For full-stack development:**

Open 3 terminal tabs:

**Tab 1: Backend**
```bash
cd packages/backend
bun run dev
```

**Tab 2: App**
```bash
cd packages/app
bun start
```

**Tab 3: Build watcher**
```bash
# From root
bun run watch
```

---

## Verification

### Checkpoint 1: Can you build?

```bash
# From root directory
bun run build

# Expected: All packages build successfully
# Time: ~30-60 seconds
```

✅ **Success:** No TypeScript errors, all packages built

### Checkpoint 2: Do tests pass?

```bash
bun run test

# Expected: All test suites pass
# Some packages have 0 tests - that's fine
```

✅ **Success:** 0 failed tests

### Checkpoint 3: Can you run the app?

```bash
cd packages/app
bun start
# Press 'w' for web

# Expected: App opens in browser
# You should see Orbit's UI
```

✅ **Success:** App loads without errors

### Checkpoint 4: Can you run the backend?

```bash
cd packages/backend
bun run dev

# Expected: Emulators start
# Firebase UI at http://localhost:4000
```

✅ **Success:** Emulators running, can access Firebase UI

---

## Common Issues

### Issue 1: "bun: command not found"

**Cause:** Bun not installed or not in PATH

**Fix:**
```bash
# Reinstall Bun
curl -fsSL https://bun.sh/install | bash

# Add to PATH (if needed)
# Add to ~/.bashrc or ~/.zshrc:
export PATH="$HOME/.bun/bin:$PATH"

# Reload shell
source ~/.bashrc  # or source ~/.zshrc
```

### Issue 2: "Cannot find module @withorbit/core"

**Cause:** Workspace packages not linked

**Fix:**
```bash
# From root directory
bun install
bun run build

# This rebuilds and links all packages
```

### Issue 3: TypeScript errors during build

**Cause:** Version mismatch or corrupted node_modules

**Fix:**
```bash
# Clean install
rm -rf node_modules packages/*/node_modules
rm -f bun.lockb
bun install
bun run build
```

### Issue 4: "Port 5001 already in use"

**Cause:** Firebase emulator or other process using the port

**Fix:**
```bash
# Kill the process on port 5001
lsof -ti:5001 | xargs kill -9

# Or change port in firebase.json
```

### Issue 5: Expo app shows "Unable to connect"

**Cause:** Firewall or network configuration

**Fix:**
```bash
# Use tunnel mode
cd packages/app
bun start --tunnel

# Or use web version
bun run web
```

### Issue 6: "npm" commands in documentation

**Note:** This project uses Bun, not npm

**Fix:**
Replace any `npm` commands with `bun`:
```bash
npm install    → bun install
npm run build  → bun run build
npm test       → bun test
```

### Issue 7: Firebase emulator won't start

**Cause:** Firebase CLI not installed or Java missing

**Fix:**
```bash
# Install Firebase CLI
npm install -g firebase-tools

# Install Java (required for emulators)
# macOS:
brew install openjdk@11

# Ubuntu:
sudo apt-get install openjdk-11-jdk
```

### Issue 8: Metro bundler cache issues

**Cause:** Stale cache in React Native/Expo

**Fix:**
```bash
cd packages/app

# Clear all caches
rm -rf .expo node_modules
bun install

# Start with cache reset
bun start --clear
```

---

## Project Structure Quick Reference

**From root directory:**

```
orbit/
├── packages/
│   ├── app/              # Mobile app (React Native + Expo)
│   ├── backend/          # Firebase Cloud Functions
│   ├── ui/               # Shared UI components
│   ├── core/             # Core domain logic
│   ├── api/              # API type definitions
│   ├── api-client/       # API client implementation
│   ├── store-*/          # Storage implementations
│   ├── web-component/    # Embeddable web component
│   └── ...
├── package.json          # Root workspace config
├── bun.lockb             # Bun lockfile
└── docs/
    └── learning/         # ← YOU ARE HERE
        └── GETTING_STARTED.md
```

**For more details:** See [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)

---

## Development Commands Cheat Sheet

**From root directory:**

```bash
# Install dependencies
bun install

# Build all packages
bun run build

# Watch mode (rebuild on changes)
bun run watch

# Run all tests
bun run test

# Run tests for specific packages
cd packages
jest --projects core api-client ingester

# Lint code
bun run lint

# Fix lint issues
bun run lint:fix

# Run everything (build + test + lint)
bun run checkall
```

**App-specific (from packages/app):**

```bash
# Start development server
bun start

# Run on iOS simulator
bun run ios

# Run on Android emulator
bun run android

# Run in web browser
bun run web

# Build for web
bun run build:web
```

**Backend-specific (from packages/backend):**

```bash
# Start emulators
bun run dev

# Build functions
bun run build

# Run backend tests
bun run test

# Deploy to Firebase (prod)
bun run deploy
```

**UI/Storybook (from packages/ui):**

```bash
# Start Storybook
bun run storybook

# Build Storybook static site
bun run storybook:build
```

---

## Environment Variables

**For the app** (packages/app):

Create `.env.local` (optional):
```bash
# API endpoint (defaults to localhost in dev)
EXPO_PUBLIC_API_URL=http://localhost:5001

# Other config...
```

**For the backend** (packages/backend):

Firebase configuration is in `firebase.json` and `.firebaserc`

Secrets are managed through Firebase:
```bash
firebase functions:secrets:set SECRET_NAME
```

⚠️ **Don't commit secrets!** `.env.local` and `.env` files are gitignored.

---

## Editor Setup

### VS Code (Recommended)

**Extensions to install:**
1. ESLint (`dbaeumer.vscode-eslint`)
2. Prettier (`esbenp.prettier-vscode`)
3. TypeScript and JavaScript Language Features (built-in)
4. React Native Tools (`msjsdiag.vscode-react-native`) - optional

**Workspace settings** (create `.vscode/settings.json`):
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true
}
```

### Debugging Setup

**React Native debugger:**
1. Press `j` in Expo dev server
2. Opens Chrome DevTools
3. Set breakpoints, inspect state

**VS Code debugger:**
See [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) for advanced setup

---

## Understanding the Build

**What happens when you run `bun run build`?**

1. **TypeScript compilation** (`tsc -b packages/tsconfig.json`)
   - Reads `tsconfig.json` for each package
   - Compiles `.ts` and `.tsx` files
   - Generates `.js` files and `.d.ts` type definitions
   - Outputs to `dist/` directory in each package

2. **Dependency resolution**
   - Monorepo references resolve (e.g., `@withorbit/core` → `packages/core`)
   - Type checking across package boundaries
   - Incremental builds (only changed files)

3. **Build order matters**
   - Core packages build first (core, api)
   - Dependent packages build next (api-client, ui)
   - App packages build last (app, backend)

🧠 **Mental Model:** Like compiling a C++ project with multiple libraries - each package is a library, and they depend on each other.

---

## First Run Checklist

- [ ] Bun installed (`bun --version` works)
- [ ] Node.js 20+ installed (`node --version` shows v20.x+)
- [ ] Repository cloned
- [ ] `bun install` completed successfully
- [ ] `bun run build` completed without errors
- [ ] `bun run test` passes (or shows test results)
- [ ] Can start the app (`cd packages/app && bun start`)
- [ ] Can access app in browser or Expo Go
- [ ] Can start backend emulators (`cd packages/backend && bun run dev`)
- [ ] Can access Firebase UI at http://localhost:4000

**Total time:** 30-60 minutes

**Stuck?** Check [Common Issues](#common-issues) or [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md)

---

## Next Steps

**Now that you're set up:**

1. **Explore the codebase**
   - Read [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) (15 min)
   - Understand the monorepo layout

2. **Learn the architecture**
   - Read [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) (45 min)
   - Understand how components fit together

3. **Try a code tour**
   - Follow [CODE_TOURS.md](./CODE_TOURS.md) (1 hour)
   - Trace through a user interaction

4. **Make a change**
   - Try [EXERCISES.md](./EXERCISES.md) (2-4 hours)
   - Practice with guided challenges

5. **First contribution**
   - Check [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md) (4-8 hours)
   - Pick a good first issue

---

## Quick Reference

**Project uses:**
- ✅ **Bun** (not npm/yarn) for package management
- ✅ **TypeScript** for type safety
- ✅ **Monorepo** with workspaces (15+ packages)
- ✅ **React Native + Expo** for mobile
- ✅ **Firebase** for backend
- ✅ **Jest** for testing

**Key commands:**
```bash
bun install          # Install dependencies
bun run build        # Build all packages
bun run watch        # Watch mode
bun run test         # Run tests
bun run checkall     # Build + lint + test
```

**Key directories:**
```bash
packages/app         # Start here for mobile dev
packages/backend     # Start here for backend dev
packages/ui          # Start here for component dev
packages/core        # Core domain logic
docs/learning        # Learning materials
```

---

## Troubleshooting Resources

1. **This guide** - Common setup issues
2. [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) - Detailed debugging help
3. [FAQ.md](./FAQ.md) - Frequently asked questions
4. **GitHub Issues** - https://github.com/andymatuschak/orbit/issues
5. **Bun Docs** - https://bun.sh/docs/installation
6. **Expo Docs** - https://docs.expo.dev/get-started/installation/

---

**✅ Setup Complete!**

You're ready to start learning Orbit! 🚀

**Recommended next step:** [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Verified:** All commands tested on macOS and Linux
**Confidence:** High
