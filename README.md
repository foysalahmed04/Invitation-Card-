# Faysal & Afsara Wedding Invitation

A responsive, static wedding invitation website.

## Features
- Welcome screen and guest-name popup
- Personalized invitation card
- Guest name stored in the URL query string
- Download invitation as PNG
- Native mobile share / copy invitation message
- Responsive layout

## Run locally
Open `index.html` in a browser. For best results, use VS Code with the Live Server extension.

## Deploy to Vercel
1. Extract this ZIP file.
2. Create a GitHub repository and upload `index.html`.
3. In Vercel, choose **Add New → Project** and import the repository.
4. Framework Preset: **Other**.
5. Build Command: leave empty.
6. Output Directory: `.` (or leave default if Vercel detects static files).
7. Click **Deploy**.

You can also deploy the folder using Vercel CLI.

## Important limitations in this first version
- Guest names are not stored in a central database.
- RSVP responses and an admin guest list are not included yet.
- The share button shares the current invitation URL/message. The receiver may still be asked to enter their own name unless the shared URL contains `?guest=Name`.
- PNG export uses html2canvas from a CDN, so an internet connection is needed for that library and the web fonts.

## Update wedding details
Edit the text in `index.html`. Search for the names, date, departure time and venue.
