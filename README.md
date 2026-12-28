# michaeltatum.xyz

A production-ready, minimalist, and high-performance static digital CV and resume page. This repository hosts the source code for [michaeltatum.xyz](https://michaeltatum.xyz), designed to be lightweight, secure, and easily deployable.

## 🚀 Overview

This project serves as a centralized professional hub, showcasing technical expertise in Linux Engineering, Systems Administration, and open-source infrastructure. It is built using standard web technologies to ensure maximum compatibility and near-instant load times.

* **Fast & Lightweight:** Zero heavy frameworks or unnecessary dependencies.
* **Production-Ready:** Optimized for high availability and performance.
* **Modern Standards:** Validated HTML5 and CSS3.
* **CI/CD Integrated:** Automated deployment workflows via GitHub Actions.

## 🛠 Tech Stack

* **Frontend:** HTML5, CSS3, JavaScript.
* **Infrastructure:** Hosted as a static site with custom DNS management.
* **Automation:** GitHub Actions for continuous integration and deployment.
* **Security:** Standard security headers, `robots.txt`, and `.nojekyll` for GitHub Pages optimization.

## Repository Layout

Every tracked file in this repository, by group:

* **Pages** (self-contained HTML, CSS, and JavaScript):
  `index.html` (home and resume), `projects/index.html`
  (projects), and `siftdns/index.html` (the SiftDNS project
  sunset page).
* **Icons:** `favicon.ico` and `apple-touch-icon.png` at the
  root, with matching copies for each subpage at
  `projects/favicon.ico`, `projects/apple-touch-icon.png`,
  `siftdns/favicon.ico`, and `siftdns/apple-touch-icon.png`.
* **Assets:** `assets/documents/AMT-ResumeB-v1.3.pdf` (the
  downloadable resume), `assets/images/profile-cleaned.jpg`,
  `assets/images/marek-piwnicki-pzbm-wp8fa0-unsplash.jpg`, and
  `assets/images/network-diagram.png`.
* **Site configuration:** `CNAME` (custom domain), `.nojekyll`
  (serve the files as-is on GitHub Pages), `robots.txt`, and
  `sitemap.xml`.
* **Automation:** `.github/workflows/ci.yml` (hardened CI,
  SHA-pinned actions), `.github/workflows/static.yml` (GitHub
  Pages deployment), `.github/dependabot.yml` (weekly action
  pin updates), `.github/pull_request_template.md`, and
  `scripts/git_commit_and_push.sh` (commit and push helper).
* **Repository configuration:** `.editorconfig`,
  `.gitattributes`, `.gitignore`, `.mdlrc` (markdownlint),
  `.pre-commit-config.yaml`, `.yamllint`, `CODEOWNERS`, and
  this `README.md`.

---

## Maintained by A. Michael Tatum — Cloud Linux Engineer
