# wyze1.github.io

Public web pages for the Fencepost farm app. Only the legal pages live here; the app code is in the private wyze1/fencepost repo.

- Home page: https://wyze1.github.io/fencepost/
- Privacy policy: https://wyze1.github.io/fencepost/privacy-policy.html
- Terms of service: https://wyze1.github.io/fencepost/terms.html
- Delete your account: https://wyze1.github.io/fencepost/delete-account.html

The source copies are in wyze1/fencepost under `legal/`. Edit them there, then copy the changed files here.

## Bale Counter tap to add

- `.well-known/assetlinks.json` lets the Bale Counter app (`com.shadowservices.balecounter`) open links to `https://wyze1.github.io/bale/add` by itself. It lists the debug key that the test APKs are signed with. Add the Play Store signing key before release.
- `bale/add/index.html` is what a phone without the app sees. The count rides after the `#` in the link and is never sent to this site.

The app code is in the private wyze1/bale-counter repo.
