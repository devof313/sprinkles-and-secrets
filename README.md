# Sprinkles & Secrets

The Madaar holiday bake share invitation: Thursday, 10 December, 3:00 pm, Bait Al-Reem.

The site has three pages: **Invitation → Reply → The Table**. When a guest replies, the site picks a hand-drawn sticker from what they're baking and takes them to the Table.

## Connect the guest list (Firebase, free Spark plan)

Without this, replies are kept only in each visitor's own browser.

1. In console.firebase.google.com, click **Add project** and name it `sprinkles-and-secrets`. You can turn Analytics off.
2. Open **Build → Authentication → Get started → Sign-in method** and enable **Anonymous**.
3. Open **Build → Firestore Database → Create database** and choose production mode and a nearby location. Then go to the **Rules** tab, paste in `firestore.rules` and click **Publish**.
4. Open **Project settings → Your apps**, click **Web (</>)** and register the app. Copy the `firebaseConfig` values into `config.js`.
5. Open **Authentication → Settings → Authorized domains** and add your GitHub Pages domain, for example `yourname.github.io`.

To remove a reply, use **Firestore Database → Data → rsvps**.

## Host on GitHub Pages

Push this folder to a repository, then open **Settings → Pages** and set **Deploy from branch** to `main`, folder `/ (root)`.
