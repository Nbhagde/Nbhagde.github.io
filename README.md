# Nbhagde — GitHub Universe

A responsive, dark 3D-galaxy-inspired GitHub portfolio that loads **public** profile and repository data live from the GitHub REST API.

## Live website
https://Nbhagde.github.io/

## Run locally
No build tools or dependencies are required.

1. Open this repository folder.
2. Open \`index.html\` in a modern browser.
3. For the most reliable local preview, run \`python -m http.server 8000\` and open \`http://localhost:8000\`.

## GitHub Pages
This repository is named \`Nbhagde.github.io\` and the website files are committed to the root of the \`main\` branch.

To make the site public, open **Settings → Pages** and select **Deploy from a branch**, branch **main**, folder **/(root)**, then Save. Wait for the deployment to finish and open the Live website URL above.

## Live data
The page reads:
- \`GET https://api.github.com/users/Nbhagde\`
- \`GET https://api.github.com/users/Nbhagde/repos?per_page=100&page=N&sort=updated&type=owner\` (paginated until all public repositories are loaded)

Only public repository data is shown. Unauthenticated GitHub API requests are rate-limited; if the limit is reached, wait and use Refresh. Do not place a personal access token in public frontend JavaScript.

## Customize
Edit \`const USER = "Nbhagde";\` in \`index.html\` if you want to point it at another public GitHub account.
