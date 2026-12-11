# IMRANIA COMPANY

Luxury car investment platform frontend, packaged as a repository-ready project.

## Files
- `index.html` — the supplied IMRANIA COMPANY application.
- `app.py` — lightweight Python local web server (Python standard library only).

## Run locally in Termux

```bash
pkg update
pkg install python unzip -y
cd ~/storage/downloads
unzip -o IMRANIA-COMPANY-READY.zip
cd IMRANIA-COMPANY
python app.py
```

Open `http://127.0.0.1:8000` in your phone browser. Stop the server with `Ctrl+C`.

If port 8000 is already in use:

```bash
PORT=8080 python app.py
```

Then open `http://127.0.0.1:8080`.

## Create your own GitHub repository and push

Create an empty repository on GitHub first (do not add a README there). Then run:

```bash
cd ~/storage/downloads/IMRANIA-COMPANY
git init
git add .
git commit -m "Initial IMRANIA COMPANY platform"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your actual repository URL.

## Important current limitations

This package preserves the uploaded HTML application. Its account data is stored in the browser's `localStorage`, so it is browser/device-local and is **not** a shared online database. The included `app.py` only serves the website; it does not provide online registration, cross-device login, payment processing, or persistent server-side account storage.

The current HTML also contains a client-side management-account check and payment recipient details. Client-side checks are not secure authentication. Before accepting real deposits or handling real user funds, replace these with a properly secured backend, server-side admin authentication, verified payment integration, and appropriate legal/compliance review. The displayed investment returns are application settings, not guaranteed or verified returns.

## Deployment

For static hosting, publish the repository's root directory and use `index.html` as the entry page. `app.py` is for local testing; static hosts generally do not run it.
