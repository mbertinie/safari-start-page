# Safari Start Page

A personal start page for Safari on Mac and iPhone. It shows a search box over a frosted glass background, styled to look like Chrome's new tab page. It is a single HTML file with no dependencies or build step.

This is a personal project and is not affiliated with or endorsed by Google.

## Features

- Search box that sends searches to Google, with a button for AI Mode
- Voice search, using the browser's built-in speech recognition where it is available
- Image search, which uploads the picture you pick to Google Lens
- Buttons that start an AI Mode prompt for creating images or brainstorming
- Shortcuts you can add and remove, saved only in your own browser
- Layouts for desktop and phone screens
- A page color chosen so that Safari's top bar blends into the background image on a Mac in light mode

## Tech stack

Plain HTML, CSS and JavaScript.

## Usage

**On a Mac:** open `index.html` in Safari, then go to **Safari > Settings > General** and click **Set to Current Page** next to Homepage. Set new windows and new tabs to open with Homepage.

**On an iPhone:** open the published page in Safari, then choose **Share > Add to Home Screen**.

To change the background, replace `background.jpg` with another JPEG of the same name.

## Project structure

- `index.html`: the whole page, including styles and scripts
- `background.jpg`: the background image
- `home-icon.png`: the Home Screen and tab icon
