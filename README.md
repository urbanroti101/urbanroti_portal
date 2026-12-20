# Urban Roti sign-in

One sign-in page for the Urban Roti apps. Each app stays in its own GitHub repository.

## Publish
1. Create a repository named `urbanroti_portal` and upload these files (`index.html`, `icon-192.png`, `README.md`).
2. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
3. Open `https://urbanroti101.github.io/urbanroti_portal/`.

## Settings
At the top of the script in `index.html`: `PB` is the PocketBase address, and `APPS` holds each app's link. Change a link there if a repository is renamed.

## How it works
Sign-in uses the PocketBase `users` accounts. The portal saves the sign-in in the browser under the keys both apps already read (`pbtoken` for the Purchase Register, `ur_pb_token` and `ur_pb_model` for Catering), then opens the chosen app. Apps under `urbanroti101.github.io` share the same browser storage, so each starts already signed in. Signing out of either app signs out of both.

If an app is opened while signed out, it sends the person to this page. Add `?direct=1` to the catering address to use its own sign-in page instead (useful if this page is ever down).

Staff accounts are created in PocketBase `users` by an administrator; there is no sign-up here. Never commit passwords or keys.
