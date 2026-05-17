# Quick Start Guide - Gemstone Employee Management

Get up and running in 5 minutes!

## For Developers

### 1. Setup (2 minutes)

```bash
# Install dependencies
npm install
# or
pnpm install

# Start development server
npm run dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 2. Login as Admin

- Go to `http://localhost:3000/admin/login`
- Email: `rizwanaliswm2000@gmail.com`
- Password: `8505072141`
- Click "Sign In"

### 3. Test the App (2 minutes)

**Admin Features:**
1. Click "Employees" in sidebar
2. Click "Add Employee" button
3. Fill in employee details:
   - Name: "John Doe"
   - Mobile: "9876543210"
   - Address: "New Delhi"
   - Joining Date: Today's date
   - Salary: "30000"
   - Employee ID: "EMP-001"
4. Click "Add Employee"

**Add Attendance:**
1. Click "Attendance" in sidebar
2. Click "Add Attendance"
3. Select employee: "John Doe"
4. Set date, check-in (9:00 AM), check-out (6:00 PM)
5. Hours auto-calculate (9 hours)
6. Click "Add Attendance"

**View Employee Record:**
1. Go to home page: `http://localhost:3000`
2. Search for "John Doe"
3. Select month
4. Click "View Record"
5. See attendance and monthly stats

### 4. Build for Production

```bash
npm run build
# Output: dist/ folder ready for Netlify
```

---

## For Deployment (Netlify)

### Option 1: Drag & Drop
1. Go to [Netlify](https://netlify.com)
2. Drag `dist` folder here
3. Done! Your site is live

### Option 2: GitHub + Netlify
1. Push code to GitHub
2. Go to Netlify > New site from Git
3. Select your repo
4. Netlify auto-builds and deploys
5. Get live URL

### Option 3: Netlify CLI
```bash
npm install -g netlify-cli
npm run build
netlify deploy --prod --dir=dist
```

---

## Admin Credentials

```
Email: rizwanaliswm2000@gmail.com
Password: 8505072141
```

---

## Key Features

### Public (No Login Required)
- Search employees by name
- View attendance records
- Check salary & advances
- View monthly statistics

### Admin Only
- Add/edit/delete employees
- Record attendance
- Manage payments
- Generate reports
- Export to CSV
- Settings & profile

---

## File Locations

```
src/
├── pages/          # Page components
├── components/     # Reusable components
├── context/        # Auth context
├── utils/          # Helper functions
├── firebase.js     # Firebase config
└── App.jsx         # Main router
```

---

## Important URLs

- Home: `http://localhost:3000/`
- Admin Login: `http://localhost:3000/admin/login`
- Admin Dashboard: `http://localhost:3000/admin/dashboard`
- Employee Record: `http://localhost:3000/employee/:id/:month`

---

## Database Structure

### Collections
- `employees` - Employee profiles
- `attendance` - Daily check-in/out
- `payments` - Salary advances
- `admins` - Admin users
- `monthlyReports` - Generated reports

### Authentication
- Firebase Email/Password Auth
- Role-based access (Admin only)

---

## Troubleshooting

### Port Already in Use
```bash
# Use different port
npm run dev -- --port 3001
```

### Module Not Found
```bash
# Reinstall dependencies
rm -rf node_modules
npm install
```

### Firebase Connection Issue
- Check `src/firebase.js` config
- Verify Firebase project is created
- Check internet connection

---

## Next Steps

1. **Customize Branding**
   - Update logo in sidebar
   - Change colors in `tailwind.config.js`
   - Update company name in `src/App.jsx`

2. **Add More Users**
   - Go to Admin > Employees
   - Click "Add Employee"
   - Fill details and save

3. **Deploy**
   - See DEPLOYMENT.md for full guide
   - Build: `npm run build`
   - Deploy to Netlify

4. **Customize Features**
   - Edit components in `src/pages/`
   - Update validation in `src/utils/validation.js`
   - Modify styles in `src/index.css`

---

## Performance Tips

- Use Chrome DevTools (F12) to debug
- Check Console for errors
- Use Lighthouse for performance audit
- Monitor Firebase usage in console

---

## Common Tasks

### Change Admin Password
1. Go to Firebase Console
2. Authentication > Users
3. Find admin user
4. Click three dots > Change password

### Add New Admin User
1. Firebase Console > Authentication
2. Create new user with email/password
3. Go to Firestore > admins collection
4. Add document with user's Firebase UID

### Export Monthly Report
1. Admin Dashboard > Reports
2. Select month
3. Click "Download CSV"
4. Opens in Excel/Sheets

### Reset Demo Data
1. Go to Firebase Console
2. Firestore > Delete all data
3. Restart app
4. Add test data again

---

## API & Data Format

### Employee Object
```javascript
{
  id: "unique-id",
  name: "John Doe",
  mobile: "9876543210",
  address: "New Delhi",
  joiningDate: "2024-01-15",
  salary: 30000,
  employeeId: "EMP-001",
  photoURL: "https://..."
}
```

### Attendance Object
```javascript
{
  id: "unique-id",
  employeeId: "emp-id",
  date: "2024-05-17",
  checkIn: "09:00",
  checkOut: "18:00",
  hours: 9,
  createdAt: timestamp
}
```

### Payment Object
```javascript
{
  id: "unique-id",
  employeeId: "emp-id",
  date: "2024-05-17",
  amount: 5000,
  type: "advance", // or "payment"
  description: "Personal work",
  createdAt: timestamp
}
```

---

## Support

- **Docs**: See README.md and DEPLOYMENT.md
- **Firebase**: https://firebase.google.com/docs
- **React**: https://react.dev
- **Vite**: https://vitejs.dev

---

**Ready to build?** Run `npm run dev` and start coding!

Last Updated: 2024
