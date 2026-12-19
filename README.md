# Static Notion Favicon

When you set an icon for a page on [Notion](https://www.notion.so) it will
automatically update the favicon (i.e., the little icon in your browser tab) to
the icon for the page whenever you visit it.

This addon always displays the default Notion favicon instead of switching the
favicon to the icon of the currently activated page. You can also supply a
custom favicon URL via the addon's options page.

This addon is published here:
https://addons.mozilla.org/en-US/firefox/addon/static-notion-favicon/

## Development

The addon is a plain WebExtension with no build step required.

To load it temporarily in Firefox:

1. Open `about:debugging#/runtime/this-firefox`
2. Click **Load Temporary Add-on…**
3. Select the `manifest.json` file in the repository root

## Testing

Unit tests cover `fix_favicon.js` and `options.js` using [Jest](https://jestjs.io/) with a jsdom environment.

```bash
npm install
npm test
```

## Releasing

Run the **Tests** workflow manually (Actions, Tests, Run workflow) on `main`
with the new version, e.g. `1.5.3`. The release job runs only for `main`, one
run at a time. After the tests pass, it:

1. bumps the version in `manifest.json`, `package.json` and
   `package-lock.json` and commits it,
2. packages `manifest.json`, `src/` and `icons/` into `notion-favicon.zip`,
3. submits the same files to addons.mozilla.org (AMO) as a new listed version
   with `web-ext sign`,
4. pushes the version commit and creates the GitHub release with
   `notion-favicon.zip` and generated notes, preceded by a fixed line saying
   that Dependabot updates are not listed.

AMO accepts each version number only once. The commit is pushed only after
AMO accepted the upload. If the run fails before that, `main` is unchanged and
you can run the same version again. If the **Submit to AMO** step itself
fails, first check the AMO developer hub: the upload may have gone through. If
the run fails after that (for example the
push is rejected because `main` moved during the upload, or the GitHub release
step fails), AMO already has the version and the runner's commit is lost.
Either redo the bump on the current `main`, push it and create the release by
hand with `gh release create`, or release the next version.

AMO signs and publishes the version once it passes review. The workflow does
not wait for that. Review results arrive by email and on the AMO developer hub.

The submission uses the repository secrets `AMO_JWT_ISSUER` and
`AMO_JWT_SECRET`: the JWT issuer and JWT secret from
https://addons.mozilla.org/developers/addon/api/key/.

Pull requests labelled `dependencies` (all Dependabot PRs) are left out of the
release notes, see `.github/release.yml`. They change only development
tooling, never the shipped files.
