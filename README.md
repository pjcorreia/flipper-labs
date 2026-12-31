# Flipper Labs — Project 0

**Target domain:** `flipper.labs.pt`  
**Challenge:** 101 progressively harder Flipper Zero projects in 2027, plus Project 0 (this website).

A dependency-free, self-hostable website and public portfolio. All 101 project records, the 52-equipment readiness schedule, the initial €424 incremental budget and the weekly schedule come from the challenge workbook and custom capstone additions. The site also includes a lab journal and a technical reference to the dolphin firmware system.

## 1. Run locally

No package installation or build is required. Serve the `docs` folder over HTTP instead of opening the HTML file directly.

```bash
python3 -m http.server 8080 --directory docs
```

Open `http://localhost:8080`. On Windows you can use `py -m http.server 8080 --directory docs` instead.

## 2. Recommended deployment: GitHub Pages

This is the recommended setup for the public project journal. The website and its published state are ordinary version-controlled files; there is no database, API service, PHP, build system or front-end hosting dependency.

1. Create a GitHub repository, for example `flipper-labs`, and choose **Public** if you want to share your challenge. Do not initialize with a conflicting README if uploading the whole package via Git.
2. Copy the contents of this folder into the repository. The repository root must contain `docs/`, `deploy/` and `README.md`.
3. If using Git locally, replace the placeholder below with your actual repository URL:

   ```bash
   git init
   git add .
   git commit -m "Project 0: Flipper Labs website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/flipper-labs.git
   git push -u origin main
   ```

   Alternatively, upload the files using GitHub’s website, preserving the `docs/` folder.

4. Open repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/docs`, then save. GitHub will publish the site.
5. Under Pages settings, enter `flipper.labs.pt` as the custom domain. The included `docs/CNAME` already contains this name. Verify ownership of your domain in GitHub as recommended by GitHub.
6. In the DNS provider for `labs.pt`, add a CNAME record for host `flipper` pointing to `YOUR-USERNAME.github.io` (or your organization’s GitHub Pages hostname). Use the actual GitHub username or organization name; do not point to a repository path. Check for conflicting records before making changes.
7. Once DNS resolves and the TLS certificate is provisioned, enable **Enforce HTTPS** in the Pages settings.

Do not change existing DNS records or nameservers unrelated to `flipper.labs.pt`. The specific DNS target depends on your GitHub account; this package does not create repositories, modify DNS or request certificates.

Official guidance:

- [Configure your GitHub Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Configure a custom domain and HTTPS](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

## 3. Publish after each project

The public website is a read-only published snapshot, synchronized between devices through Git, **not an online multi-user editing database**. This deliberately avoids exposing an API token or allowing visitors to edit your public record.

1. Open the website and choose **Edit draft**. Open the relevant project, update its status, actual expenses, completion date, results and a public link if applicable.
2. Update hardware readiness from the Hardware page. Lead times can be changed; the order-by date is recalculated from first-use date minus lead time.
3. Save your changes. The dashboard, schedule and journal update immediately in your local draft, with draft edits stored in the browser. Drafts are not yet published.
4. Click **Export progress.json**. Replace the repository file **`docs/progress.json`** with the downloaded file. Commit the replacement:

   ```bash
   git add docs/progress.json
   git commit -m "Update Flipper Labs project progress"
   git push
   ```

   Or use GitHub’s Upload files interface in the `docs` directory, replacing `progress.json` and committing it.

5. Wait for the Pages deployment, switch to **View published** or open the site in another browser, and refresh. Your published data should now be shared across devices. The previous draft can be discarded after verifying the published version.

If you edit from more than one device, start each new draft from the latest published state. Do not overwrite another editor’s changes; merge them in Git or coordinate sequentially. Your browser draft can be exported and imported elsewhere. Keep a backup before discarding it.

The published data is the JSON file, not browser local storage. Browser storage may be disabled or cleared; export before leaving. Published Git history provides a version history.

### Marking Project 0 complete

After the site is live at `flipper.labs.pt`, open Project 0, select **Done**, add your deployment notes and public project URL, export and commit `progress.json`. Project 0 remains separate from the 101-project target.

### Privacy and lawful use

Do not publish private order details, access-card identifiers, Wi-Fi credentials, access tokens, personal contact data, or sensitive lab logs. Public Git history can preserve information even after a later deletion. Use only equipment and systems you own or have explicit permission to test; comply with local RF restrictions and low-voltage safety requirements.

## 4. Alternative: your own Nginx or Apache hosting

Copy **only the contents of `docs/`** to the document root of your virtual host, for example `/var/www/flipper.labs.pt`. Use the example configurations under `deploy/` as a starting point, adapting paths to your environment. Use your existing TLS/reverse-proxy setup and DNS provider to serve HTTPS. Sample configs are HTTP-only and do not provision certificates.

```bash
sudo mkdir -p /var/www/flipper.labs.pt
sudo cp -a docs/. /var/www/flipper.labs.pt/
```

For Git-managed hosting you can deploy from a checkout or automate copying `docs/` after a Git push. Updates follow the same export/replace workflow. The site requires no server-side code, since the latest request was for public GitHub Pages hosting and a version-controlled publication workflow.

## 5. Files

| File | Purpose |
| --- | --- |
| `docs/index.html` | Application shell and navigation |
| `docs/styles.css` | Responsive visual design |
| `docs/app.js` | Dashboard, project/hardware editing, schedule, journal and export/import logic |
| `docs/roadmap.json` | 101 project and 52 equipment records, derived from the challenge workbook plus custom additions |
| `docs/progress.json` | Published mutable progress snapshot (replace after each update) |
| `docs/CNAME` | GitHub Pages custom domain |
| `docs/.nojekyll` | Disable Jekyll processing |
| `deploy/nginx.conf` | Example virtual host for Nginx |
| `deploy/apache.conf` | Example virtual host for Apache |

The original roadmap estimates are illustrative planning allowances rather than market quotes. Reusable hardware is counted once. Project 0 costs are kept separate from the €424 challenge estimate. Technical references link to the source documentation, with version-related caveats.

This is an independent personal learning project and is not affiliated with Flipper Devices. Choose an appropriate license for your own original project content before distributing or accepting contributions; linked firmware sources retain their respective licenses.
