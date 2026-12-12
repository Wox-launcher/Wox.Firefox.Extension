# Wox Firefox extension

Search open tabs in [Wox](https://github.com/Wox-launcher/Wox) and switch to them with Enter.

1. Install the [official extension](https://addons.mozilla.org/en-US/firefox/addon/wox/) and a desktop Wox release with native browser integration.
2. In Wox’s Browser plugin settings, enable **Connect browser extensions**.
3. Type `browser` followed by a tab title or URL in Wox.

The background extension connects through Native Messaging and automatically retries when Wox starts later or restarts. Open the popup to check its status or retry immediately.

## Local build

Run `npm ci` and `npm run build`. In `about:debugging#/runtime/this-firefox`, load `dist/manifest.json` as a temporary add-on.
