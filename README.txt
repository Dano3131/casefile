CASE FILE  -  how to put it online (free, about 15 minutes, easiest from a computer)

WHAT'S IN THIS FOLDER
  index.html             the app
  manifest.webmanifest   tells phones the app's name and icon
  sw.js                  lets it open with no signal
  *.png                  the icons

PUT IT ONLINE WITH NETLIFY (free)
  1. Unzip this file on your computer so you have a "casefile-app" folder.
  2. Go to app.netlify.com and make a free account (sign in with email or Google).
  3. Go to app.netlify.com/drop and drag the whole casefile-app folder onto the page.
  4. In a few seconds you get a web address like  random-name-123.netlify.app
  5. Site settings > Change site name > pick something like  casefile-324
     Your address becomes  casefile-324.netlify.app

PUT IT ON YOUR PHONE
  iPhone:  open the address in Safari > Share button > Add to Home Screen
  Android: open it in Chrome > menu (three dots) > Install app / Add to Home screen
  The yellow clipboard icon shows up, and it opens full screen like an app.

GIVE IT TO COWORKERS
  Just text them the address. Nobody needs an account or Claude.
  Each person's cases stay on their own phone. You never see their data.

IMPORTANT FOR USERS
  - Cases live on the phone only. Use "Save backup" now and then and email the
    file to yourself. "Restore" puts it back on a new phone.
  - On iPhone, use it from the home screen icon. Safari can clear data from
    websites that haven't been opened in a while.

UPDATING LATER
  Drag the new folder onto the "Deploys" tab of your site in Netlify.
  In sw.js, change VERSION (casefile-v1 -> casefile-v2) so phones pick up the update.
