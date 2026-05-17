# Gemstone Employee Management System

A modern, premium employee management web application built with React, Vite, Firebase, and Framer Motion. Designed specifically for gemstone companies to manage employee attendance, salary, and monthly reports.

## Features

### Public Features
- **Employee Search**: Search employees by name or ID
- **Monthly Selection**: Choose any month to view records
- **Employee Details**: View personal information, attendance, and payment details
- **Monthly Statistics**: Automatic calculation of working days, hours, salary, and advances

### Admin Dashboard
- **Employee Management**: Add, edit, and delete employees with profile photos
- **Attendance Tracking**: Record check-in/check-out times with automatic hour calculation
- **Payment Management**: Track salary advances and payments
- **Monthly Reports**: Generate comprehensive reports with CSV export
- **Admin Settings**: Manage profile and security settings

## Tech Stack

- **Frontend Framework**: React 18.3
- **Build Tool**: Vite 5.4
- **Styling**: Tailwind CSS 3.4
- **Animations**: Framer Motion 10.18
- **Backend**: Firebase (Auth, Firestore, Storage)
- **Routing**: React Router DOM 6.30
- **Notifications**: React Hot Toast 2.6
- **Icons**: Lucide React

## Installation

### Prerequisites
- Node.js 16+ and npm/pnpm
- Firebase account with Firestore database

### Steps

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd gemstone-employee-management
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   pnpm install
   ```

3. **Configure Firebase** (if needed)
   - The project includes pre-configured Firebase credentials
   - To use your own Firebase project, update `src/firebase.js`

4. **Start development server**
   ```bash
   npm run dev
   # or
   pnpm dev
   ```

5. **Open in browser**
   - Navigate to `http://localhost:3000` (or the URL shown in terminal)

## Firebase Setup

### Collections Structure

```
employees/
├── id
├── name
├── mobile
├── address
├── joiningDate
├── salary
├── employeeId
└── photoURL (optional)

attendance/
├── id
├── employeeId
├── date
├── checkIn (HH:MM format)
├── checkOut (HH:MM format)
├── hours (calculated)
└── createdAt

payments/
├── id
├── employeeId
├── date
├── amount
├── type (advance/payment)
├── description (optional)
└── createdAt

admins/
├── uid (Firebase Auth UID)
├── email
└── createdAt
```

### Firebase Security Rules

Replace the rules in your Firebase Console with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Employees - Public read, Admin write
    match /employees/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Attendance - Public read filtered by employee, Admin write
    match /attendance/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Payments - Public read filtered by employee, Admin write
    match /payments/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Monthly Reports - Read only for authenticated
    match /monthlyReports/{document=**} {
      allow read: if request.auth != null;
      allow create, update, delete: if isAdmin();
    }

    // Admins - Only admin access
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

## Admin Login

### Default Admin Credentials

- **Email**: `rizwanaliswm2000@gmail.com`
- **Password**: `8505072141`

### First Login

1. Navigate to `/admin/login`
2. Enter the credentials above
3. Click "Sign In"
4. Access the admin dashboard

## Usage Guide

### For Employees
1. Go to homepage
2. Search your name or employee ID
3. Select the desired month
4. Click "View Record"
5. View your attendance and salary details

### For Admins
1. Login with admin credentials
2. Use sidebar to navigate between sections
3. **Employees**: Add/edit/delete employees
4. **Attendance**: Record daily check-in/check-out
5. **Payments**: Track salary advances
6. **Reports**: Generate monthly reports and export as CSV
7. **Settings**: Manage profile and security

## Deployment

### Netlify Deployment

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Deploy to Netlify**
   - Option A: Manual upload of `dist` folder
   - Option B: Connect GitHub repository to Netlify
   - Option C: Use Netlify CLI
     ```bash
     npm install -g netlify-cli
     npm run build
     netlify deploy
     ```

3. **Configure redirects** (already in `netlify.toml`)
   - All routes redirect to `index.html` for SPA routing

### Environment Variables
No environment variables needed - Firebase config is embedded (production-ready for demo).

For production deployments, consider:
- Moving Firebase config to `.env` file
- Adding authentication tokens
- Implementing rate limiting

## File Structure

```
src/
├── components/
│   ├── Button.jsx
│   ├── Input.jsx
│   ├── Loading.jsx
│   └── Toast.jsx
├── context/
│   └── AuthContext.jsx
├── pages/
│   ├── Home.jsx
│   ├── EmployeeDetails.jsx
│   ├── AdminLogin.jsx
│   ├── AdminDashboard.jsx
│   └── admin/
│       ├── EmployeeManagement.jsx
│       ├── AttendanceManagement.jsx
│       ├── PaymentManagement.jsx
│       ├── MonthlyReports.jsx
│       └── AdminSettings.jsx
├── utils/
│   ├── dateUtils.js
│   └── validation.js
├── firebase.js
├── App.jsx
├── main.jsx
└── index.css
```

## Key Features Explained

### Automatic Hour Calculation
- Check-out time minus check-in time
- Example: 9:00 AM to 6:00 PM = 9 hours
- Displays in attendance records and monthly reports

### Monthly Statistics
- **Working Days**: Number of attendance records
- **Total Hours**: Sum of all daily hours
- **Salary**: Monthly salary from employee profile
- **Advances**: Sum of all advance payments
- **Remaining Balance**: Salary - Advances

### Report Generation
- CSV export of monthly data
- Includes all employees with their stats
- Download directly from admin panel

## Performance Optimizations

- Lazy loading with motion animations
- Optimized Firestore queries with filters
- Image optimization for profile photos
- CSS and JS minification in production build
- Responsive design for mobile devices

## Styling

### Color Scheme
- **Primary**: Gold (#d4af37) - Premium, luxury feel
- **Secondary**: Emerald (#10b981) - Fresh, professional
- **Dark**: Dark Navy (#030712 - #1f2937) - Premium background
- **Glass**: Glassmorphism effect with backdrop blur

### Typography
- Clean, modern sans-serif
- Semantic color usage
- Dark mode optimized

## Troubleshooting

### Firebase Connection Issues
- Verify Firebase config in `src/firebase.js`
- Check Firestore security rules
- Ensure Firebase services are enabled

### Build Errors
- Clear `node_modules` and reinstall
- Delete `.vite` folder
- Check Node.js version (use 16+)

### Login Issues
- Verify admin credentials
- Check Firestore `admins` collection exists
- Ensure Firebase Auth is enabled

## Mobile Responsive

- Fully responsive design
- Mobile-optimized navigation
- Touch-friendly buttons and forms
- Tested on Android browsers

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Android)

## Security Considerations

1. **Data Protection**: Firebase security rules enforce role-based access
2. **Authentication**: Email/password with Firebase Auth
3. **Photo Storage**: Private storage with Access Control
4. **CORS**: Configured for Netlify deployment
5. **Input Validation**: Client-side validation on all forms

## Future Enhancements

- [ ] Two-factor authentication
- [ ] Email notifications
- [ ] Salary slip generation (PDF)
- [ ] Bulk employee import
- [ ] Leave management
- [ ] Performance analytics dashboard
- [ ] Mobile app (React Native)
- [ ] API for third-party integrations

## Support & Documentation

For more information:
- Firebase Docs: https://firebase.google.com/docs
- React Docs: https://react.dev
- Vite Docs: https://vitejs.dev
- Tailwind CSS: https://tailwindcss.com
- Framer Motion: https://www.framer.com/motion

## License

This project is created for Gemstone Company. All rights reserved.

## Contact

For support or inquiries, please contact the development team.

---

**Last Updated**: 2024  
**Version**: 1.0.0  
**Status**: Production Ready
