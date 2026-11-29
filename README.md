# Audio subjective tests web interface

The idea of this project is to give an easy-to-use web-interface to run subjective audio tests.

- [Usage](#usage) – for researchers who want to run a test.
- [Development](#development) – for contributors who want to modify the interface.

## Usage

No Node.js is required.

1. Download `subjective-tests.zip` from the latest [Release](../../releases) and unzip it.
2. Edit `subjective_test_config.json` to set up your test and put your audio files in `test_signals/`. Paths in the config are relative to the unzipped folder. No rebuild is needed.
3. Serve the folder with any static web server (nginx, Apache, `npx serve`, ...). It works from the server root or from a subfolder. Opening `index.html` directly from disk does not work.
4. Participants open the server address in a browser. At the end of the test, an `answers.csv` file is downloaded on their computer, and they send it back to you.

Example nginx server block:
```
server {
    listen 80;
    root /var/www/subjective-tests;
    index index.html;
}
```

## Development

This interface is tested under node.js v21.4.0 and react v18.2.0. Install [node.js](https://nodejs.org/en/) and run `npm install` inside the repository folder.

The test configuration lives in `public/subjective_test_config.json`.

### `npm start`

Runs the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

### `npm run build`

Builds the app for production into the `build` folder.

### Releases

Pushing a tag such as `v1.0.0` triggers the "Build and release" GitHub Actions workflow, which builds the app and attaches `subjective-tests.zip` to a GitHub Release. The workflow can also be run manually to get the zip as a workflow artifact.