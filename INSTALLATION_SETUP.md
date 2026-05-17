# Installation & Setup Guide

Complete step-by-step guide to install and set up the Gemstone Employee Management System.

## System Requirements

- **Node.js**: 16 or higher
- **npm or pnpm**: Latest version
- **Git**: For version control (optional)
- **Browser**: Modern browser (Chrome, Firefox, Safari, Edge)
- **Internet**: For Firebase connectivity

## Installation Steps

### Step 1: Extract Project Files

1. **Download ZIP**
   - Download the project ZIP file
   - Extract to your desired location
   - Example: `C:\projects\gemstone-employee-management`

2. **Or Clone from Git**
   ```bash
   git clone <repository-url>
   cd gemstone-employee-management
   ```

### Step 2: Open Terminal

1. **Windows**: 
   - Right-click folder > "Open PowerShell here"
   - Or: Win + R > `cmd` > `cd` to project folder

2. **macOS/Linux**:
   - Open Terminal
   - `cd` to project folder

### Step 3: Install Dependencies

```bash
npm install
```

Or with pnpm:
```bash
pnpm install
```

**What this does**:
- Downloads all required packages
- Creates `node_modules` folder (~200 MB)
- Updates `package-lock.json` or `pnpm-lock.yaml`
- Takes 2-5 minutes

**If this fails**:
```bash
# Clear cache and retry
npm cache clean --force
npm install
```

### Step 4: Verify Installation

```bash
npm list
```

Should show:
- react@18.x.x
- vite@5.x.x
- firebase@10.x.x
- And other dependencies

### Step 5: Start Development Server

```bash
npm run dev
```

**Output should show**:
```
  VITE v5.4.21  ready in 123 ms
  ➜  Local:   http://localhost:5173/
  ➜  press h to show help
```

### Step 6: Open in Browser

- Click the link: `http://localhost:5173/`
- Or copy into address bar
- Browser opens automatically in some cases

---

## Firebase Setup (Cloud Database)

### Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click "Create a project"
3. Project name: "Gemstone Employee Management"
4. Continue through setup
5. Click "Create project"
6. Wait for creation (1-2 minutes)

### Step 2: Enable Authentication

1. Left menu > "Build" > "Authentication"
2. Click "Get started"
3. Choose "Email/Password" provider
4. Toggle "Enable" to ON
5. Scroll to bottom, click "Save"

### Step 3: Create Admin User

1. Still in Authentication > "Users" tab
2. Click "Add user"
3. **Email**: `rizwanaliswm2000@gmail.com`
4. **Password**: `8505072141`
5. Click "Add user"
6. Copy the **User UID** (long string)

### Step 4: Enable Firestore

1. Left menu > "Build" > "Firestore Database"
2. Click "Create database"
3. Choose region closest to you
4. Start in **Production mode** (important for security)
5. Click "Enable"

### Step 5: Create Admin Document

1. Still in Firestore > Collections tab
2. Click "Create collection"
3. Collection name: `admins`
4. Click "Next"
5. Document ID: Paste the **User UID** from Step 3
6. Click "Auto-ID" and paste instead
7. Add field:
   - Field name: `email`
   - Type: `string`
   - Value: `rizwanaliswm2000@gmail.com`
8. Click "Save"

### Step 6: Enable Storage

1. Left menu > "Build" > "Storage"
2. Click "Get started"
3. Accept default rules
4. Choose region
5. Click "Done"

### Step 7: Get Firebase Config

1. Click gear icon > "Project settings"
2. Scroll to "Your apps"
3. If no app exists, click `</>` to create web app
4. Copy the config object
5. **Optional**: Update `src/firebase.js` with your config
   - Current config already works for demo

### Step 8: Set Security Rules

1. Go to Firestore Database > Rules tab
2. Click "Edit rules"
3. Delete all content
4. Paste this:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Employees - Public read, Admin write
    match /employees/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Attendance - Public read, Admin write
    match /attendance/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Payments - Public read, Admin write
    match /payments/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Monthly Reports - Public read, Admin write
    match /monthlyReports/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Admins - Admin only
    match /admins/{document=**} {
      allow read, write: if isAdmin();
    }

    function isAdmin() {
      return request.auth != null && 
             exists(/databases/$(database)/documents/admins/$(request.auth.uid));
    }
  }
}
```

5. Click "Publish"
6. Confirm in dialog

---

## Testing the Installation

### Test 1: Home Page
1. Navigate to `http://localhost:5173/`
2. Should see Gemstone logo and search
3. Search for any employee name
4. Click "View Record"
5. Should show employee details

### Test 2: Admin Login
1. Navigate to `http://localhost:5173/admin/login`
2. Email: `rizwanaliswm2000@gmail.com`
3. Password: `8505072141`
4. Click "Sign In"
5. Should see admin dashboard

### Test 3: Add Employee
1. In admin dashboard, click "Employees"
2. Click "Add Employee"
3. Fill form:
   - Name: "Test User"
   - Mobile: "9876543210"
   - Address: "Test Address"
   - Joining Date: Today
   - Salary: "30000"
   - Employee ID: "TEST-001"
4. Click "Add Employee"
5. Should show success message

### Test 4: Check Data
1. Go home page (`http://localhost:5173/`)
2. Search "Test User"
3. Click "View Record"
4. Should see the newly added employee

---

## Common Installation Issues

### Issue 1: Node.js not found
**Error**: `'node' is not recognized`

**Solution**:
- Download & install from nodejs.org
- Restart terminal/command prompt
- Verify: `node --version`

### Issue 2: npm install fails
**Error**: `npm ERR! code ERESOLVE`

**Solution**:
```bash
npm install --legacy-peer-deps
```

### Issue 3: Port already in use
**Error**: `Port 5173 already in use`

**Solution**:
```bash
npm run dev -- --port 3000
```

### Issue 4: Module not found
**Error**: `Cannot find module 'react'`

**Solution**:
```bash
rm -rf node_modules
npm install
```

### Issue 5: Firebase connection error
**Error**: `Firebase config missing`

**Solution**:
- Check Firebase config in `src/firebase.js`
- Verify Firebase project is created
- Check internet connection

---

## Project Structure After Installation

```
gemstone-employee-management/
├── node_modules/              ← Downloaded packages
├── src/
│   ├── pages/                 ← Page components
│   ├── components/            ← Reusable components
│   ├── context/               ← Auth context
│   ├── utils/                 ← Helper functions
│   ├── firebase.js            ← Firebase config
│   ├── App.jsx                ← Main router
│   └── main.jsx               ← React entry
├── dist/                      ← Build output (after build)
├── package.json               ← Dependencies
├── vite.config.js             ← Vite config
├── tailwind.config.js         ← Tailwind config
├── netlify.toml               ← Netlify config
└── README.md                  ← Documentation
```

---

## Development Commands

### Start Development Server
```bash
npm run dev
```
- Runs app at `http://localhost:5173/`
- Hot reload enabled (changes show instantly)
- Ctrl+C to stop

### Build for Production
```bash
npm run build
```
- Creates `dist/` folder
- Optimized & minified
- Ready to deploy
- Takes 5-10 seconds

### Preview Production Build
```bash
npm run preview
```
- Runs production build locally
- For testing before deployment
- Ctrl+C to stop

---

## Deploying to Netlify

### After Installation is Working Locally

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy Option A: Drag & Drop**
   - Go to netlify.com
   - Login or create account
   - Drag `dist` folder to Netlify
   - Site goes live immediately

3. **Deploy Option B: GitHub + Netlify**
   - Push code to GitHub
   - Go to app.netlify.com
   - New site from Git > Select repo
   - Netlify auto-deploys on push

4. **Deploy Option C: Netlify CLI**
   ```bash
   npm install -g netlify-cli
   npm run build
   netlify deploy --prod --dir=dist
   ```

---

## First Time Admin Setup Checklist

- [ ] Node.js installed (v16+)
- [ ] Project extracted/cloned
- [ ] Dependencies installed (`npm install`)
- [ ] Dev server running (`npm run dev`)
- [ ] Home page loads (`http://localhost:5173/`)
- [ ] Firebase project created
- [ ] Authentication enabled
- [ ] Admin user created
- [ ] Firestore database created
- [ ] Collections created (if needed)
- [ ] Security rules published
- [ ] Admin login works
- [ ] Can add employee
- [ ] Employee appears on home page
- [ ] Can view employee record

---

## Security Notes

### Before Production Deployment

1. **Change Admin Password**
   - Firebase Console > Authentication > Users
   - Click admin user > Change password
   - Don't use the demo password

2. **Update Firebase Config** (optional)
   - Create your own Firebase project
   - Update `src/firebase.js` with your config

3. **Review Security Rules**
   - Ensure rules only allow admins to write
   - Test with non-admin user

4. **Enable HTTPS**
   - Netlify automatically provides SSL
   - Always use https:// URLs

---

## Next Steps After Installation

1. **Add Real Data**
   - Login as admin
   - Add real employees
   - Record attendance
   - Add payments

2. **Customize**
   - Change company name
   - Update colors
   - Add company logo
   - Customize branding

3. **Deploy**
   - Build for production (`npm run build`)
   - Deploy to Netlify
   - Set up custom domain (optional)
   - Configure analytics (optional)

4. **Train Users**
   - Share admin login with managers
   - Train on features
   - Share employee home page link
   - Provide support

---

## Troubleshooting Guide

### Problem: Page shows blank/error
1. Check browser console (F12)
2. Look for red error messages
3. Check terminal for errors
4. Restart dev server (`Ctrl+C`, then `npm run dev`)

### Problem: Firebase data not showing
1. Check Firestore has data
2. Verify security rules are correct
3. Check browser console for errors
4. Verify user is authenticated

### Problem: Slow loading
1. Check internet speed
2. Check Firebase quota usage
3. Restart dev server
4. Check for console errors

### Problem: Styling looks wrong
1. Clear browser cache (Ctrl+Shift+Delete)
2. Check tailwind CSS is loaded
3. Verify CSS file is there
4. Restart dev server

---

## Support Resources

- **README.md** - Feature documentation
- **QUICKSTART.md** - Quick reference
- **DEPLOYMENT.md** - Deployment guide
- **Browser Console** - F12 to see errors
- **Firebase Console** - Manage data & settings
- **Netlify Dashboard** - Monitor deployment

---

## Final Check

After following all steps:

✅ Development server running  
✅ Home page accessible  
✅ Admin login works  
✅ Can add employees  
✅ Employees appear on home page  
✅ Can view employee records  

**If all checks pass: Installation complete!**

---

## Getting Help

1. **Check documentation**
   - README.md for features
   - DEPLOYMENT.md for setup
   - QUICKSTART.md for quick help

2. **Check browser console**
   - Open F12 > Console tab
   - Look for error messages
   - Copy error and search online

3. **Check Firebase console**
   - Verify data is there
   - Check security rules
   - Review authentication

4. **Verify Firebase setup**
   - All 8 steps completed
   - Rules published
   - Admin user created

---

**You're all set! Start building with:**

```bash
npm run dev
```

**Questions?** Check DOCS_INDEX.md for documentation guide.

---

Created: 2024  
Last Updated: May 2024  
Version: 1.0.0
