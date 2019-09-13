# How to install the Chrome extension in debug mode

1. First generate your Chrome Extension Manifest thusly:
`cd PROJECT_ROOT/BrowsersExtension && ./util/generate_manifest.sh Chrome`
2. Visit `chrome://extensions` in Chrome
3. Enable 'Developer mode' in top right corner
4. Click 'Load unpacked'
5. Select the browser extension folder `PROJECT_ROOT/BrowsersExtension/src`
6. 🎉 That's it. The top right corner of your browser should now show the ScreenomeX Debug Extension