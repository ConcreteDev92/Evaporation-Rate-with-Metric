# Deployment Notes

## Replace the current GitHub Pages site

Upload these files to the root of the GitHub Pages repository:

- `index.html`
- `.nojekyll`
- `README.md` optional
- `DEPLOYMENT_NOTES.md` optional

For the current public URL, the repository appears to be:

`stallcon.github.io/SCi-Dispatch-Test/`

That usually means the source repository is named:

`SCi-Dispatch-Test`

## Steps

1. Go to GitHub and open the `SCi-Dispatch-Test` repository.
2. Click **Add file** → **Upload files**.
3. Drag in the contents of this folder.
4. Choose **Commit changes**.
5. Wait for GitHub Pages to rebuild.
6. Open the public page and hard refresh:
   - Windows: `Ctrl + F5`
   - Mac: `Cmd + Shift + R`

## Important notes

- The app is a single-file HTML application.
- The live GitHub Pages home page must be named exactly `index.html`.
- Browser location access requires HTTPS. GitHub Pages uses HTTPS, so permission requests should work on the live site.
- Users can deny browser location permission and still search/select a worldwide location manually.

