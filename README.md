# Digital Studio — store website (AR / EN)

- `docs/index.html` — the customer site: buy websites, Instagram post designs and video ads; custom request form; support (FAQ + contact); order tracking. Arabic / English switch.
- `docs/admin.html` — admin panel (`/admin`): requests, statuses, quotes and replies, products, prices, stock, settings, CSV export.
- `docs/firebase-config.js` — Firebase project settings (project `digital-studio-88dca`) and the default email that receives requests.
- `firestore.rules` — database security rules (already published in the Firebase console).

The site is hosted on GitHub Pages from the `docs` folder. Data lives in Cloud Firestore.

## How emails work
Every new request is saved in Firestore and emailed to the address set in Admin > Settings, through [FormSubmit](https://formsubmit.co).
The very first request sends a one-time "Activate" email to that address. Click it, and after that every request arrives automatically.

## First admin
Open `/admin`, create an account with your email and a password, and click **Make me the admin**. Do this right away: the first account to click it becomes the admin.

## Changing the rules later
Edit `firestore.rules`, then paste it into Firebase console > Firestore > Rules and click Publish (or run `firebase deploy --only firestore:rules`).
