# Contributing to The Eternal Clock

Thanks for wanting to help. This is a small, dependency-free web app, and ideas and fixes are welcome.

## Ways to help

- **Report a bug:** open an issue with the bug template.
- **Suggest a feature:** open an issue with the feature template.
- **Send a fix:** open a pull request.

## Run it locally

```bash
git clone https://github.com/MC-MC88/ETERNAL-CLOCK-MC88.git
cd ETERNAL-CLOCK-MC88
python3 -m http.server 8080
```

Then visit `http://localhost:8080`. A local server is needed to test the service worker and the install prompt.

## Code style

- Plain HTML, CSS and JavaScript. No frameworks, no build step, no dependencies.
- Keep the app in `index.html`, apart from `sw.js` and `manifest.json`.
- No comments in the code. Use clear names instead.
- Keep it calm: soft light, subtle motion, quiet sound.
- Test on a phone and on desktop, in portrait and landscape, at different times of day.

## Pull requests

- One change per pull request, with a short description. Add a screenshot for anything visual.
- Add a line under **Unreleased** in `CHANGELOG.md`.

## License

By contributing, you agree that your work is released under the same [CC BY-NC-SA 4.0](LICENSE) license as the project.

Questions or ideas? Write to mohamed005cheikh@gmail.com.
