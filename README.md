Ride-Share

A ride monitoring platform that tracks both drivers and riders in real time, built with React, Vite, and Firebase/Firestore.

The Problem

Ride-sharing platforms need visibility into where drivers and riders are and what's happening during a trip — not just at pickup and drop-off, but throughout. Ride-Share provides a live monitoring layer for both sides of a trip, giving a real-time view of driver and rider activity as it happens.

Features
Real-time tracking for both drivers and riders
Live data sync via Firebase/Firestore
(Add 2-3 more specifics here — e.g. trip status updates, driver location updates, rider requests — whatever the app actually does beyond tracking)
Tech Stack
Frontend: React + Vite
Backend/Database: Firebase (Firestore)
Linting: ESLint
Architecture

The app uses Firestore's real-time listeners to sync driver and rider state as it changes, so both sides see live updates without manual refreshing. firestore.rules defines the access control for who can read/write which data.

Setup
bash
git clone https://github.com/chait3024/Ride-Share.git
cd Ride-Share
npm install

Create a .env file in the root (see .env.example for the required keys — you'll need your own Firebase project config: API key, auth domain, project ID, etc.). Never commit your actual .env file — it should stay listed in .gitignore.

bash
npm run dev
Status

Currently running locally. A hosted demo (Firebase Hosting or Vercel) is planned.
