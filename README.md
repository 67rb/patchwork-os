# Patchwork OS

Patchwork is a small, browser-based personal desktop for collecting notes and project ideas. It is built with plain HTML, CSS, and JavaScript. There is no build step or third-party runtime dependency.

## Try it

Clone the repository and open `index.html` in a modern browser. You can also serve the files locally:

```sh
git clone https://github.com/67rb/patchwork-os.git
cd patchwork-os
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://localhost:8000>.

## Explore

- Open the Welcome, Journal, Workbench, and About windows from the desktop or dock.
- Drag a window by its title bar. Use its window controls to close, minimize, or maximize it.
- Use the Window menu to arrange open windows or close them all.
- Press `Ctrl` or `Command` with `1`, `2`, `3`, or `4` to open the corresponding app. Press `Escape` to close an open menu.
- Edit the sample journal pages. Add project ideas and filter the workbench by category.
- See the local time in Johannesburg in the desktop header.

Journal pages, the selected journal page, and workbench ideas are saved in your browser's `localStorage`. They stay in that browser profile on that device. Patchwork has no account, server, or cross-device sync. Clearing the site's browser storage removes the saved pages and ideas. The sample projects include Show Once, Goodhand, and Patchwork OS.

## Development

The project has no package installation step. If Node.js is installed, check JavaScript syntax with:

```sh
node --check app.js
```

Run the local server command above to review the desktop in a browser. The repository does not currently include an automated test suite or production build pipeline, so check any changed interactions manually.

Contributions are welcome. Keep changes focused, describe the user problem and behavior change in a pull request, and include screenshots for visible interface updates. See [CONTRIBUTING.md](CONTRIBUTING.md) for the fork and review workflow.

## AI provenance

ChatGPT drafted the initial HTML, CSS, and JavaScript from a project brief. The app also displays this disclosure in its About window. Review and personalize the code before presenting the project as finished work.
