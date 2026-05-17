# Deployment Guide - Gemstone Employee Management

Complete guide to deploy the application on Netlify and configure Firebase.

## Table of Contents
1. [Firebase Setup](#firebase-setup)
2. [Netlify Deployment](#netlify-deployment)
3. [Post-Deployment Configuration](#post-deployment-configuration)
4. [Troubleshooting](#troubleshooting)

---

## Firebase Setup

### Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click "Create a project" (or use existing project)
3. Give it a name: "Gemstone Employee Management"
4. Accept terms and create project

### Step 2: Enable Firebase Services

1. **Authentication**
   - Go to Build > Authentication
   - Click "Get started"
   - Choose "Email/Password"
   - Enable it and save

2. **Firestore Database**
   - Go to Build > Firestore Database
   - Click "Create database"
   - Start in production mode
   - Choose your region (nearest to your location)
   - Create

3. **Storage**
   - Go to Build > Storage
   - Click "Get started"
   - Accept default settings
   - Create bucket

### Step 3: Create Admin User

1. Go to Authentication > Users
2. Click "Add user"
3. Enter email: `rizwanaliswm2000@gmail.com`
4. Enter password: `8505072141`
5. Create user

### Step 4: Add Admin to Firestore

1. Go to Firestore Database > Collections
2. Create new collection: `admins`
3. Create new document with:
   - Document ID: (Copy the Firebase UID from Authentication)
   - Add field: `email` = `rizwanaliswm2000@gmail.com`
   - Add field: `createdAt` = today's date

### Step 5: Get Firebase Config

1. Go to Project Settings (gear icon)
2. Scroll to "Your apps" section
3. Click the web icon `</>` if not already created
4. Copy the Firebase config object
5. Update `src/firebase.js` with your config (or use provided config)

### Step 6: Set Security Rules

1. Go to Firestore Database > Rules
2. Replace all content with this:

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

    // Monthly Reports - Authenticated read, Admin write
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

3. Click Publish

---

## Netlify Deployment

### Option 1: GitHub Repository (Recommended)

1. **Create GitHub Repository**
   - Go to github.com and create new repository
   - Clone locally: `git clone <repo-url>`
   - Copy all project files to this folder
   - Commit and push:
     ```bash
     git add .
     git commit -m "Initial commit"
     git push origin main
     ```

2. **Connect to Netlify**
   - Go to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Choose GitHub and select your repository
   - Settings:
     - Branch to deploy: `main`
     - Build command: `npm run build`
     - Publish directory: `dist`
   - Click "Deploy site"

3. **Configure Redirects**
   - Already configured in `netlify.toml`
   - Netlify will automatically use it

### Option 2: Manual Deployment

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Upload to Netlify**
   - Go to [Netlify](https://netlify.com)
   - Drag and drop the `dist` folder
   - Or use Netlify CLI:
     ```bash
     npm install -g netlify-cli
     netlify login
     netlify deploy --prod --dir=dist
     ```

### Option 3: Netlify CLI

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Build project
npm run build

# Deploy to Netlify
netlify deploy --prod --dir=dist

# Or for preview deployment
netlify deploy --dir=dist
```

---

## Post-Deployment Configuration

### 1. Configure Custom Domain (Optional)

1. Go to Netlify Site Settings
2. Click "Domain management"
3. Click "Add domain"
4. Enter your custom domain
5. Follow DNS configuration instructions

### 2. Set Environment Variables (Optional)

1. Go to Site Settings > Environment
2. Add build environment variable: `NODE_ENV=production`
3. Redeploy site

### 3. Enable HTTPS

- Netlify automatically provides HTTPS certificate
- Enable auto redirect from HTTP to HTTPS in Site Settings

### 4. Configure Analytics (Optional)

1. Enable Netlify Analytics in Site Settings
2. View analytics dashboard in Analytics tab

---

## Testing Deployment

### Test Public Page

1. Go to your deployed URL
2. Search for employee "rizwanaliswm2000@gmail.com" (or any employee name)
3. Select a month
4. Click "View Record"
5. Should display employee details and attendance

### Test Admin Login

1. Go to `https://your-domain.netlify.app/admin/login`
2. Login with:
   - Email: `rizwanaliswm2000@gmail.com`
   - Password: `8505072141`
3. Should redirect to admin dashboard
4. Test adding employee, attendance, payment

### Test on Mobile

1. Open deployed URL on Android/iOS browser
2. Test responsiveness and touch interactions
3. Verify all features work smoothly

---

## Production Checklist

- [ ] Firebase project created and configured
- [ ] Security rules deployed
- [ ] Admin user created in Firebase
- [ ] Admin added to `admins` collection in Firestore
- [ ] GitHub repository created (if using GitHub deployment)
- [ ] Netlify site connected and deployed
- [ ] Custom domain configured (if desired)
- [ ] HTTPS enabled (automatic with Netlify)
- [ ] Admin login tested
- [ ] Employee details page tested
- [ ] Mobile responsiveness verified
- [ ] Performance optimized (checked in Lighthouse)

---

## Troubleshooting

### Build Failures

**Error: "Cannot find module 'lucide-react'"**
- Solution: Run `npm install` again
- Check `node_modules` exists

**Error: "terser not found"**
- Solution: Run `pnpm add -D terser`
- Terser is optional dependency for minification

**Error: Large bundle size warning**
- This is informational, not an error
- Bundle will still deploy to Netlify

### Firebase Issues

**Login not working**
- Verify Firebase config in `src/firebase.js`
- Check Firebase Authentication is enabled
- Verify user email exists in Authentication

**Data not showing in employee page**
- Check Firestore collections are created
- Verify security rules are deployed
- Check browser console for errors (F12)

**Photo upload not working**
- Verify Storage bucket exists in Firebase
- Check Storage security rules allow uploads
- Ensure file is a valid image format

### Deployment Issues

**Site shows 404 error**
- Verify `netlify.toml` exists in root folder
- Check build command: `npm run build`
- Verify `dist` folder is being published

**Blank page after deployment**
- Clear browser cache (Ctrl+Shift+Delete)
- Check browser console for errors (F12)
- Verify all Firebase services are configured

**Mobile not working**
- Test on actual device or use Chrome DevTools
- Check viewport meta tag in `index.html`
- Verify responsive CSS (Tailwind is mobile-first)

### Firebase Security Issues

**Permission denied errors**
- Verify user is authenticated
- Check security rules are correct
- Verify `admins` collection has admin UID
- Check Firestore rules are in production mode

**Photos not loading**
- Verify Storage bucket is public
- Check CORS configuration in Storage
- Use direct download URL from Storage

---

## Performance Optimization

### For Production

1. **Enable Compression**
   - Netlify automatically compresses assets
   - Check Site Settings > Build & Deploy

2. **Image Optimization**
   - Firebase Storage automatically optimizes images
   - Consider using WebP format for photos

3. **Caching**
   - Netlify automatically caches assets
   - Configure cache headers in `netlify.toml` if needed

4. **Monitor Performance**
   - Use Netlify Analytics
   - Run Lighthouse audit (Chrome DevTools)
   - Check Firebase usage in console

---

## Monitoring & Maintenance

### Regular Tasks

- Check Netlify Analytics monthly
- Monitor Firebase usage (Firestore, Storage, Auth)
- Review error logs in browser console
- Test admin features monthly
- Backup important data

### Scaling

- Firebase automatically scales for your needs
- Firestore pricing is pay-as-you-go
- No server management required
- Add more regions for better performance

---

## Support Resources

- **Firebase Docs**: https://firebase.google.com/docs
- **Netlify Docs**: https://docs.netlify.com
- **Vite Docs**: https://vitejs.dev/guide/
- **React Docs**: https://react.dev

---

## Rollback Instructions

If deployment fails:

1. **From GitHub**
   - Go to Netlify Site Settings
   - Click "Deploys"
   - Select previous successful deploy
   - Click "Restore"

2. **Manual Rollback**
   - Keep previous `dist` folder backup
   - Deploy previous version via Netlify

---

Last Updated: 2024
Version: 1.0
Status: Production Ready
