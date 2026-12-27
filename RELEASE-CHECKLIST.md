# SS12 public release checklist

Use this checklist for the 0.35.0 Android alpha and revisit it whenever a build or service changes.

## Compare the public pages with the build

- Confirm the version, supported devices, publisher, monitored support address, test audience and which builds allow Google Sign-In, LAN, internet matches and Play Games.
- Check account creation, refresh and sign-out. Review guest status requests, Google SDK activity, Cloudflare routing, operator logs, backups and retention against the actual release configuration.
- Verify that private rooms and forfeits grant no progression. Check public rewards, available Credit purchases, synchronized inventory and equipment. Keep preview-only packs, disabled NanoCoins and unavailable real-money billing clearly labeled.
- Compare the signed app’s manifest, dependencies and observed network behavior with the policy and Google Play Data safety answers. A source review cannot verify production network traffic.
- Verify artwork, attribution and redistribution rights, including assets with noncommercial, share-alike or unresolved licenses. Check the original notices before publishing additional content.

## Check the player’s deletion options

- Follow **Play a player → Online → Account → Delete online account** on a test account, check cancellation and confirm that permanent deletion removes the active account and associated records.
- Verify that the public deletion URL works without an app installation or website login. Check the email link, visible fallback address and ownership-verification process. Confirm that support handles requests from former testers.
- Check backup expiry and the process for reconciling deletions after restoration. Keep instructions for clearing device copies and managing Google data separate.

## Check the published site

- Test navigation, keyboard access, mobile layout, screenshots, notices and all links under the repository’s existing Pages path. Check the staged file list for private information before publishing.
- Verify GitHub Pages deployment and HTTPS responses for all listed URLs before using them in Play Console. Confirm the privacy, support and credits links open from the game. Verify account deletion is reachable from privacy and support.
- Review [Google Play’s account deletion guidance](https://support.google.com/googleplay/android-developer/answer/13327111?hl=en) and [User Data policy](https://support.google.com/googleplay/android-developer/answer/10144311) for the release.
