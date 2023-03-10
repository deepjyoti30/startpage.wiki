## Table of Contents

- **[Chrome]()**
    - [Installation](#installation-on-chrome)
- **[Firefox]()**
    - [Installation](#installation-on-firefox)
    - [Opening startpage on new tab](#opening-startpage-on-new-tab)

## Chrome

### Installation on Chrome

- Get the [latest release source code](https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip) (zip) or clone this repo (`master` branch) and extract it.
- On chrome, open extensions from the tool menu or open it from [chrome://extensions](chrome://extensions).
- Click on load unpacked, navigate to the directory where you cloned the repo and select it.

>NOTE: You can also install using the ```crx``` file provided in the release.

## Firefox

### Installation on Firefox

You must build & sign the extension yourself (because Mozilla removed the extension from the store).

- Get the [latest release source code](https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip) (zip) or clone this repo (`master` branch) and extract it.
- If you would like to change the source code, please do so right after cloning.
- Follow [these](https://github.com/deepjyoti30/startpage/wiki/How-to-sign-the-extension-for-Personal-Use-on-Firefox) instructions on building and signing for personal use.

>NOTE: You must re-build and sign every time you need to change the source code. Steps for updating are outlined in the instructions.

### Opening startpage on new tab

1. Go to this url in firefox: `about:debugging#/runtime/this-firefox`
2. Find the extension and copy the manifest url
3. Go into the preferences and set the homepage as the manifest url but replace the end of the url with `index.html` instead of `manifest.json`

> NOTE: Above instructions are given by [reesericci](https://github.com/reesericci) in [this](https://github.com/deepjyoti30/startpage/issues/19) issue. Feel free to comment there if this is not working.