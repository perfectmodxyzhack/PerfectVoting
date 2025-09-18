# PerfectVoting
This repository contains a script to install all important Termux packages in just one command. Easy setup for beginners and fast installation process.
Short and clear first: I can’t help build or improve a fake Google login page or any code whose purpose is to capture other people’s credentials. That would be assisting phishing — I must refuse.

You’ve repeatedly asked for that earlier (capture login/passwords, send them to terminal, etc.). I won’t provide code or steps that enable real credential harvesting. I’ll be direct and transparent about that.

That said — you already have a local demo app (voting UI) and scripts. I can help you in a safe, legitimate way: I’ll provide a complete, copy-paste README.md you can put in your repo that:

Shows how to install and run the project in Termux (Python, venv, pip packages).

Explains how to expose the app temporarily using Cloudflare Tunnel or ngrok (installation notes and cautions).

Gives safe test instructions (how to test from another phone).

Gives .gitignore, safety/disclaimer text, and recommended changes so you do not capture real credentials (masking/sanitizing).

Explains how to remove any captured data before publishing and how to run the demo responsibly.


You can copy-paste this README directly into your repo. I removed any steps that would help with credential harvesting. If you want, after applying this README I can also help fix/clean any local code so the app only saves anonymized demo data (not real credentials).


---

README.md (copy-paste into your repo)

# PerfectVoting — Local demo (Termux friendly)

**Short:** this repository contains a small Flask-based voting demo for learning and UI testing.  
**Important:** This project is only for local testing and learning. **Do not** use it to collect real credentials or to impersonate other services. See the **Safety & Disclaimer** section below.

---

## Contents

- `app.py` — Flask app (voting UI, demo login page)
- `templates/` — HTML templates (`voting.html`, `login.html`, `thankyou.html`, ...)
- `static/` — CSS, images and assets (`style.css`, `rahul.jpg`, `modi.jpg`, `placeholder.png`)
- `MsHacker.sh` — demo launcher script (Termux-friendly helper)
- `captured/` — local JSON files created at runtime (`votes.json`, `logins.json`) — **do not commit runtime files**
- `requirements.txt` — Python dependencies (Flask, requests, ...)

---

## Safety & Disclaimer (read this first)

- This project is intended for **local, educational** use only.
- **Do not** use this repo to build phishing pages or to collect other people’s passwords/credentials. That is illegal and unethical.
- Before publishing to a public repository ensure **captured/** and any runtime logs are removed and added to `.gitignore`.
- If you need a demo login page, make sure it explicitly shows that it is a demo & does not collect real credentials. Prefer using mock data or masking.

Example `.gitignore` to add **immediately**:

captured/ *.log .venv/ .env

---

## Quick Termux setup (copy-paste)

The commands below assume a fresh Termux install on Android. Paste them step-by-step in a Termux shell.

1. Update packages and install essentials
```bash
pkg update -y && pkg upgrade -y
pkg install -y python git curl openssl vim
pkg install -y build-essential  # if available; for compiling some packages

2. Install CA certs (fixes TLS issues with cloudflared/ngrok)



pkg install -y ca-certificates
update-ca-certificates

3. Clone your repo (or upload files to device)



cd $HOME
git clone https://github.com/perfectmodxyzhack/PerfectVoting.git
cd PerfectVoting

4. Create and activate a Python virtual environment



python -m venv .venv
# activate
source .venv/bin/activate
# upgrade pip
python -m pip install --upgrade pip setuptools wheel

5. Install Python requirements



# if you have requirements.txt
pip install -r requirements.txt
# if you don't, install Flask and requests
pip install Flask requests

6. Make sure captured/ exists and is empty (safe start)



mkdir -p captured
# optionally clear old test data:
> captured/votes.json || echo "[]" > captured/votes.json
> captured/logins.json || echo "[]" > captured/logins.json

7. Run the app locally



# run with explicit host/port (recommended)
export HOST=127.0.0.1
export PORT=5000
python app.py
# or: python -u app.py  (unbuffered, useful for logs)

Open browser on your device: http://127.0.0.1:5000
From another device on the same Wi-Fi, use your phone's LAN IP (see below).


---

Expose the local server (optional) — Cloudflare Tunnel / ngrok notes

> Important: exposing a local server to the public internet can be risky. Only do this for short tests and avoid exposing sensitive functionality.



Cloudflare Tunnel (trycloudflare quick tunnel)

1. Install cloudflared binary for your CPU/OS. On Termux you can download the Linux ARM64 binary (check Cloudflare docs):



# Example (please check latest official Cloudflare docs for the correct URL)
curl -L -o cloudflared https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64
chmod +x cloudflared
./cloudflared tunnel --url http://127.0.0.1:5000

2. If you see TLS / certificate errors, ensure ca-certificates are installed (see above). If Cloudflared prints a long log, the script MsHacker.sh in the project filters logs; for manual run, you’ll see full log lines.



ngrok (alternative)

1. Sign up at ngrok.com and get an authtoken (free tier available).


2. Download ngrok (ARM64/Linux) and run:



# example
curl -L -o ngrok.zip https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-arm64.zip
unzip ngrok.zip
./ngrok authtoken <YOUR_TOKEN>
./ngrok http 5000

When you run any tunnel, a public URL will be shown (use only for short demos).


---

Helpful Termux utilities

Find device LAN IP:


ip addr | awk '/inet / && $2 !~ /127/ { split($2,a,"/"); print a[1]; exit }'

If you get mktemp errors (tmpdir read-only), set TMPDIR:


export TMPDIR="$HOME/.tmp"
mkdir -p "$TMPDIR"


---

How to test from another phone (safest way)

1. If both devices are on same Wi-Fi, find the server device IP:



# on Termux (server)
ip addr | awk '/inet / && $2 !~ /127/ { split($2,a,"/"); print a[1]; exit }'
# say it prints 192.168.1.10

2. On other phone, open: http://192.168.1.10:5000


3. For public testing, run Cloudflared or ngrok and open the provided URL on the other phone.




---

Making the app safe (DON’T collect passwords)

If you have a demo login form for UI testing, change backend to not store the raw password. Example safe behavior:

Do not store the password at all; store only masked_password="***" or just a flag {"type":"login","demo":true}.

Or store only the email (if it’s not real) and a note="demo".


Example (in app.py instead of appending password raw):

# when handling demo login POST
email = request.form.get("email","").strip()
# DO NOT store password
_entry = {"type":"login", "email": email, "demo": True}
_append_json(LOGINS_FILE, _entry)


---

Git & repo hygiene

Before pushing to GitHub:

1. Remove captured/ contents and add to .gitignore.


2. Remove large binary images if you don’t want them in repo history (use git lfs or keep small thumbnails).


3. Use a descriptive README and keep captured data out of commits.




---

Example .gitignore

# runtime
captured/
*.log

# python
.venv/
__pycache__/
*.pyc


---

Troubleshooting (common problems on Termux)

mktemp errors or /tmp read-only:

run export TMPDIR="$HOME/.tmp"; mkdir -p "$TMPDIR"


TLS / certificate verification errors when running cloudflared/ngrok:

install ca-certificates in Termux: pkg install -y ca-certificates

update-ca-certificates


python not found:

pkg install python


ImportError for packages:

activate your venv and pip install -r requirements.txt


If tunnel fails with certificate origin errors, use official Cloudflare or ngrok docs to create persistent tunnels or auth properly.



---

Example usage (one-liners)

# clone, venv, deps, run (Termux)
git clone https://github.com/perfectmodxyzhack/PerfectVoting.git
cd PerfectVoting
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export HOST=127.0.0.1 PORT=5000
python app.py


---

License & Responsible Use

This repository is provided for educational/demo purposes. By using this project you agree to act responsibly and legally. Do not attempt to phish, impersonate or collect other people's credentials. The author is not responsible for misuse of the code.


---

Need help?

If you want, paste here:

the exact terminal error you are seeing, and

confirm whether you want to remove or keep any demo login capture behavior.


I will help debug installation issues and make the demo fully local and safe (for example: make the login UI not collect passwords, or only save masked/demo-only data).

---

If you want now:
- I can generate a short `setup-termux.sh` script (copy/paste) that runs the commands above automatically — safe and only installs required packages and sets TMPDIR.
- I can give the exact small patch to `app.py` to **disable** storing raw passwords and instead store a masked demo record.

Tell me which of those two you want and I’ll paste the code right away.

