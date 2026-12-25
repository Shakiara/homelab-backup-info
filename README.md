# Shakiara Home Lab Backup

Public information for Shakiara Feliciano’s personal backup utility in the Shakiara Home Lab project (`shakiara-home-lab`). This site explains how Restic, Rclone and Google Drive are used. It cannot sign in to Google, access files or run backups.

## Files

- `index.html` provides the overview, backup process and contact details.
- `privacy.html` explains the full Drive scope, actual operations, retention and revocation.
- `terms.html` describes authorized use and recovery responsibilities.
- `assets/css/styles.css` contains shared styles and the embedded JetBrains Mono Latin font with its SIL Open Font License.
- `.nojekyll` keeps GitHub Pages from processing the site with Jekyll.
- `README.md` documents deployment and maintenance.

The site uses HTML5, inline SVG and CSS. No JavaScript, package installation, build step or backend is required.

## Publish with GitHub Pages

1. Push the reviewed files to the root of `main` in `Shakiara/homelab-backup-info`.
2. Open [Settings → Pages](https://github.com/Shakiara/homelab-backup-info/settings/pages).
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select **main** and **/(root)**, then **Save**. Leave the custom domain blank.
5. Check the Pages deployment in **Actions**, then open each address while signed out.

| Page | Expected address |
| --- | --- |
| Overview | https://shakiara.github.io/homelab-backup-info/ |
| Privacy Policy | https://shakiara.github.io/homelab-backup-info/privacy.html |
| Terms of Use | https://shakiara.github.io/homelab-backup-info/terms.html |

## Maintenance

Open each HTML file directly in a browser. Keep internal paths relative to the project directory. Update shared navigation and contact details on all three pages together. Check keyboard focus, skip links, color contrast, mobile layouts and all destinations before pushing. After Pages is enabled, pushes to main trigger publication.

Review disclosures whenever OAuth permissions, credential handling, data use or retention change. Confirm actual practices before publishing policy updates. The configured [Drive scope](https://developers.google.com/workspace/drive/api/guides/api-specific-auth) is broader than the repository operations. Never describe it as folder-limited.

## Public repository safeguards

Review the entire staged diff, including commit metadata. Never commit OAuth secrets or tokens, credential files, passwords, private keys, infrastructure addresses, internal domains, firewall rules, network diagrams, private Docker settings, logs or backup contents. Keep analytics, trackers, forms and cookies out of the site. Use only the public contact address.
