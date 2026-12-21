# Contributing to Patchwork OS

Bug reports, focused fixes, and small improvements are welcome.

## Local review

Patchwork has no package installation or build step. Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit <http://localhost:8000>. After JavaScript changes, run `node --check app.js`.

## Send a change

Open an issue first for a larger feature so the scope can be discussed. For a focused fix or small improvement, fork the repository, clone your fork, and make a branch:

```sh
git clone https://github.com/<your-username>/patchwork-os.git
cd patchwork-os
git switch -c fix/short-description
```

Review the change in a browser and submit a pull request against `67rb/patchwork-os`. Explain the problem, the behavior you changed, and how you checked it. Include before-and-after screenshots for visible interface updates. Do not include private notes or browser storage data.

Patchwork is currently a browser-only prototype. If a change adds a server or account requirement, explain why it is needed in the pull request.
