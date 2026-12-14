<p align="center">
  <img src="assets/icon.svg" width="96" height="96" alt="GitHub KPIs icon">
</p>

<h1 align="center">GitHub KPIs</h1>

<p align="center">
  <b>GitHub forgets your traffic after 14 days. GitHub KPIs keeps it for good.</b><br>
  A self-hosted dashboard for views, clones, downloads, referrers and search terms across all of your repositories.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3-3776AB?logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen" alt="No dependencies">
  <img src="https://img.shields.io/badge/self--hosted-Caddy-1F88C0?logo=caddy&logoColor=white" alt="Self-hosted with Caddy">
  <img src="https://img.shields.io/badge/privacy-no%20IPs%20logged-success" alt="No IP addresses logged">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License"></a>
</p>

https://github.com/user-attachments/assets/ba73a0ae-7f08-4cd0-883a-2675336fe8c5

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshot-dark.png">
    <img src="assets/screenshot-light.png" width="900" alt="GitHub Stats dashboard for one month with sample data: eight numbers in one row (views, unique visitors, clones, unique cloners, website visits, search clicks, browser flashes, downloads) with their change, and a daily clones chart whose bars are split by repository, with each bar's total on top and a Share column naming every repository">
  </picture>
  <br><sub>The dashboard with sample data, in light or dark mode to match your GitHub theme.</sub>
</p>

---

GitHub's Insights tab only shows the last 14 days. GitHub KPIs collects them every 6 hours
into a permanent history, and each run re-fetches the whole 14-day window, so missed days
fill themselves in.

## ✨ Features

- 📈 **Views and clones** per repository, plus **release downloads per day** (GitHub only
  reports all-time totals).
- 🔗 **Referring sites and popular content**, saved daily so GitHub's top-10 lists don't vanish.
- 🌐 **GitHub Pages visits** and ⚡ **browser flashes** (ESP Web Tools) through a tiny,
  cookie-free page counter; 🔍 **Google search terms** from Search Console (optional).
- 🧩 **Bars split by repository**, each with its own color and pattern, the total on top
  and a Share column naming every repository.
- 🗓️ **Any period**: a day, the last 7 days, month, 6 months, year, 2 or 5 years (up to
  the latest complete day), or all time, with % change against the period before.
- 🖱️ **Interactive**: hover a number for each repository's share, click it to open its
  chart; collapse what you don't need; **Reset view** to start over. Light and dark mode.
- 📥 **Export to Excel**: the selected period and repositories as an .xlsx file, with a
  sheet for the totals, each chart and each table, every row included.
- 🪶 **Zero dependencies and private**: standard-library Python, one HTML file, pings
  logged without IP addresses, tokens root-only on the server and in your Mac's Keychain.

## 🚀 Quick start

**You need:** a Mac (the deploy script uses zsh and the Keychain), an Ubuntu server you
can reach as `root` over SSH, and a GitHub token.

1. **Create a token** at
   [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new)
   (**All repositories**, **Administration: Read-only**) and store it in your Keychain:
   ```sh
   security add-generic-password -a "$USER" -s github-traffic-dashboard -w
   ```
2. **Deploy.** Set `SSH_KEY=...` (optionally `LOGIN_USER=...`) in `deploy/server.env`, then:
   ```sh
   ./deploy/deploy.sh setup <server-ip> [domain] [count-domain]   # Caddy, collector, HTTPS, login
   ./deploy/deploy.sh token                                       # sends the token and collects once
   ./deploy/deploy.sh login                                       # shows the URL, user and password
   ```
   No domain? You get HTTPS at `traffic.<ip-with-dashes>.sslip.io`. A server that already
   runs Caddy keeps its sites; the dashboard is added with one `import` line.
3. **Page counter** (optional): add it to each GitHub Pages page, then push:
   ```sh
   python3 deploy/install-counter.py <repo-name> ../<repo>/docs/index.html
   ```

<details>
<summary><b>Google search terms (optional)</b></summary>

Verify your Pages site in Google Search Console, then:

1. [Google Cloud Console](https://console.cloud.google.com/): new project, enable the
   **Google Search Console API**.
2. **IAM & Admin → Service accounts**: create one (no roles), then **Keys → Add key → JSON**.
3. [Search Console](https://search.google.com/search-console) → **Settings → Users and
   permissions → Add user**: the service account's email, permission **Restricted**.
4. Run `./deploy/deploy.sh search ~/Downloads/<key>.json`, then delete the file.

</details>

## 🛠️ Day to day

```sh
./deploy/deploy.sh status      # next run, recent log, data file
./deploy/deploy.sh run         # collect right now
./deploy/deploy.sh update      # after editing collect.py or dashboard.html
./deploy/deploy.sh password    # change the login password
./deploy/deploy.sh backup      # copy traffic.json to ./backups/
./deploy/deploy.sh token       # after renewing the GitHub token (update the Keychain first)
./deploy/deploy.sh open | ssh  # open the dashboard / a shell on the server
./deploy/deploy.sh remove      # take the dashboard off the server (keeps the data)
```

Token expired? The dashboard shows a banner; renew it within 14 days and nothing is lost.
Also: `site` (rewrite the Caddy sites) and `search` (resend the Search Console key).

<details>
<summary><b>What goes where on the server</b></summary>

| What | Where |
|---|---|
| Dashboard | `https://<site>/` (Caddy, Let's Encrypt, basic-auth login) |
| Ping endpoint | `https://<count-site>/` (public, for the page counter) |
| History | `/srv/github-traffic/data/traffic.json` (never pruned) |
| Collector | `/opt/github-traffic/collect.py`, run by `github-traffic.timer` |
| Secrets | `/etc/github-traffic/` (root-only) |
| Caddy sites | `/etc/caddy/github-traffic.caddy`, imported from the main `Caddyfile` |

Caddy only reloads once no proxied connections (e.g. WebSockets) are open; set
`FORCE_RELOAD=1` to skip the wait.

</details>

## 📊 Reading the numbers

- Days are **UTC**, as on GitHub. **Unique** visitors and cloners are counted per day, so
  a period total counts someone who came on 3 days 3 times.
- **Clones are mostly not people** (bots, CI, archives). **Views include your own.**
- **Referring sites / popular content** are GitHub's 14-day lists, not period totals.
- **Pings are anonymous**: ad blockers hide some. Treat them as an indication, not an audit.
- Blank days were never collected (not zero); lighter bars are incomplete. The dashboard's
  **How to read this** card has the details.

## 💻 Try it locally

```sh
python3 collect.py      # token from GITHUB_TOKEN, the Keychain, or `gh auth token`
open dashboard.html     # reads data/ next to the script
```

## 🤝 Contributing

Issues and pull requests are welcome; please keep `collect.py` free of third-party packages.

## 📄 License

[MIT](LICENSE)
