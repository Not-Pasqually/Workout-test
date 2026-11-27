WORKOUT PLANNER: PUT IT ON YOUR PHONE

What's in this folder
  index.html               the app
  manifest.webmanifest     tells your phone its name and icon
  sw.js                    lets it work offline
  icon-*.png               home screen icons

Why it needs a web address
  Phones only let a web page install and work offline when it comes from a
  secure (https) web address. Opening index.html straight from your files
  works, but it won't install or work offline.

Step 1: put the folder online (free, about 5 minutes)
  Upload this whole folder, with all files together, to any free static
  web host, for example:
    - Netlify (drag and drop the folder onto its deploy page)
    - GitHub Pages
    - Cloudflare Pages
  You'll get an https link. Only people with the link can find it, and your
  workout data never goes to the host. It stays on your phone.

Step 2: install it
  iPhone or iPad: open the link in Safari, tap Share, then "Add to Home Screen".
  Android: open the link in Chrome, tap the menu, then "Install app"
           (or use the Install app button in the app's Settings tab).

Step 3: protect your data
  Open the app from your home screen, go to Settings, and tap
  "Protect my data" if it shows. Then tap "Download backup file" now and then.

Good to know
  - Everything saves on your phone automatically, every time you tap.
  - The installed app keeps its own data, separate from the browser tab.
    To move data, use Download backup file, then Import backup file.
  - On iPhone, Safari can clear saved data for a site you haven't opened in
    about a week of browsing. Apps added to the home screen aren't affected,
    which is one more reason to install it.
  - When you update the app, upload the new files to the same place. The app
    picks up the new version the next time you open it with a connection.

Reminders
  - Daily practice and workout reminders can be added to your phone's
    calendar from the app (Bodyweight tab and Settings). Calendar alerts work
    even when the app is closed.
  - Notifications from the app itself only fire while it's open or recently
    used, because phones pause web apps in the background.
