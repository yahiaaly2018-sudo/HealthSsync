# HealthSync Demonstration Starter

A browser-based React/Vite prototype for the HealthSync school healthcare journey.

## Run locally
1. Install Node.js (LTS).
2. Extract this ZIP.
3. Open a terminal in the extracted `healthsync-demo-starter` folder.
4. Run `npm install`
5. Run `npm run dev`
6. Open the local URL shown by Vite.

## Try the prototype
Use the role switcher at the top to preview:
- HealthSync Main Admin (private platform-owner view)
- School Portal
- Parent App
- Student App

Use the language switch to preview English and Arabic.

## Important limitations
This is a front-end demonstration only. It uses fictional sample records and simulated actions. Excel import, OTP, notifications, exports, staff approval, SOS delivery, and persistence are not connected to real services. Do not enter real student, parent, or medical information. It has no production authentication, database, access-control enforcement, or security certification.

## Product decisions represented
- Main Admin is separate from the School Portal.
- Only Main Admin can create schools and enroll students.
- School prepares the spreadsheet; Main Admin reviews and activates enrollment.
- Parent OTP is sent to the parent's registered mobile number (simulated).
- Student username is Student ID; parent creates initial password.
- Parent can manage reports; student is view-only for medical records.
- SOS is simulated; no actual emergency service is contacted.
- Arabic/English interface switch.
- Target includes nursery through secondary and international/private schools.

## Before production
The real system requires secure authentication, server-side role authorization, database/RLS design, audited medical-record handling, verified parent-child relationships, SMS/OTP integration, push notifications, secure file storage, privacy/legal review, backups, and deployment hardening.
