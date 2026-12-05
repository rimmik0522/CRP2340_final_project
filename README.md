# Seoul Neighborhood Policy Guide — GitHub Pages

This directory contains the public static site only. It is self-contained: `index.html` includes the map geometry and aggregated administrative-dong indicators; it does not require the research GeoPackages or Python environment to run.

## Publish with GitHub Pages

1. Create or choose a GitHub repository. Check the repository visibility before publishing: a public repository and its Pages site can be viewed by anyone.
2. Copy the contents of this directory (`index.html`, `.nojekyll`, and this README) into the repository root, or into a `docs/` directory.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the branch containing the files, and select `/ (root)` or `/docs` to match their location. Save.
5. Wait for the Pages deployment to finish, then open the URL shown in the Pages settings.

GitHub Pages does not publish this nested `pages/` folder automatically through the branch setting. Copy its contents to the repository root or `docs/`, or set up a GitHub Actions workflow that uploads this folder.

## Public data and interpretation

The page embeds aggregated statistics and environmental classifications for 426 Seoul administrative dongs, including exploratory HVI4 values. Publishing makes those values accessible to site visitors. The page does not contain household-level records or personal form responses. Form entries stay in the visitor's browser and are not submitted by the site.

The page is a research prototype, not an eligibility determination service. Dong-level indicators do not establish a household's policy eligibility, indoor temperature, health impact, or actual ventilation behavior. Official agencies make eligibility decisions. Review the embedded policy dates, figures, and source links before public release, and refresh them when the underlying guidance changes.

## Updating the page

Replace `index.html` with the refreshed public build, then commit and push the changed file. The Python generator in the research project reads local GeoPackages and is not included here; do not add raw source data or large working GeoPackages to this public folder.
