# `gartic-cellulart` wiki

Gartic Cellulart is a Chromium/Gecko extension adding extra functionalities to Gartic Phone.

To read about the tools a.k.a. functionalities a.k.a. modules, see [Modules](./Modules).

To get the full experience of this wiki (complete with module icons and example HTML), grab a local copy of this wiki (`git clone https://github.com/Kuixz/gartic-cellulart.wiki.git`) and inspect the Markdown files with a more powerful MD editor.

# Channels
To install the RELEASE version (checked for stability and buglessness),
visit Cellulart's extension page for either 
[Chrome](https://chrome.google.com/webstore/detail/pjeenahidnpjaajbiidagnackjdhnlam)
or
[Firefox](https://addons.mozilla.org/addon/gartic-cellulart/).

To install the BETA version (mostly stable, newer features that are still being worked on, some bugs), 
installation instructions are further down on this page.

To install the ALPHA version (nightly / very unstable), 
follow the same instructions as above, but clone the `latest` branch instead of the `sandbox` branch.

# Installation
These are instructions for installing the BETA channel of Cellulart.

### TL;DR (If you know what you're doing)
1. Clone the repo
2. Build Cellulart with `pnpm build`
3. Load the resultant `dist` folder as an unpacked extension in `chrome://extensions`

### If you're new to stuff like this
1. On your computer, navigate to the local directory where you want to store Cellulart
2. Run the following command to copy Cellulart down to your machine:
`git clone https://github.com/Kuixz/gartic-cellulart.git`
3. In the new folder, run `pnpm i` and `pnpm build`. This will create a `/dist` folder
4. In your browser, navigate to <chrome://extensions>
5. Turn on "Developer Mode" and select "Load Unpacked"
6. Select the `/dist` folder
7. To get the latest Cellulart beta, run `git pull` and `pnpm run build`; then, reload your unpacked beta in <chrome://extensions>


# Contact

Kuixz can be reached as:
- u.quixz@gmail.com 
- #quixz0033 on Discord

Please understand that this is a passion project with one maintainer, 
so response times might not be very prompt.

Thank you for your understanding. Kuixz
