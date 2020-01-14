Welcome to the videospeed wiki!

# Updating to the latest version
- If you have installed [the version from the Chrome Web Store](https://chrome.google.com/webstore/detail/video-speed-controller/nffaoalbilbmmfgbnbgppjihopabppdk) this should automatically get updated
- But you can also manually trigger a update by going to the Extensions list via [chrome://extensions](chrome://extensions) or Windows > Chrome
[[images/Go to Extensions.png]]
- And clicking the "Update" button
[[images/Click Update button.png]]

# Loading the latest version of the extension / Loading an Unpacked Extension
- Currently when a code change is made, a new version of the extension is not automatically updated in the Chrome web store (currently it requires a manual process to upload a new version)
- This means that bug fixes can be fixed in the latest code base but no new version is uploaded into the Chrome web store
- It is possible to load the latest code base in your browser but
   - **it will not auto update**
   - it will not transfer any customization options you previously have
- If you wish to do so, follow the steps below

## Steps
1. Download the latest ZIP file from the main repository page https://github.com/igrigorik/videospeed
[[images/Download Zip file.png]]
2. Extract / Unzip the ZIP file
[[images/Extract Zip file.png]]
3. Go to the Extensions list via [chrome://extensions](chrome://extensions) or Windows > Chrome
[[images/Go to Extensions.png]]
4. Disable existing extension by toggling it and ensure it is is turned off
[[images/Disable Existing Extension.png]]
5. Click "Load Unpacked" button
[[images/Load Unpacked.png]]
6. Select the folder that was previously extracted in Step 2
[[images/Load Extension Directory.png]]
7. The extension should now be enabled and you will be running the latest version
[[images/Unpacked Extension enabled.png]]

# Removing the Unpacked Extension
1. Go to the Extensions list via [chrome://extensions](chrome://extensions) or Windows > Chrome
[[images/Go to Extensions.png]]
2. Identify the Unpacked Extension that was previously installed (click the "Details" button" and scroll down and under **Source** it should mention `Unpacked Extension` and indicate the location of the directory)
[[images/Unpacked Extension source.png]]
3. Click the "Remove" button (from Extension listing) or "Remove Extension" (from Extension details page)
[[images/Click Remove.png]]
[[images/Click Remove extension.png]]
4. (Optional) Re-enable the previously disabled extension that was downloaded from the Chrome Web Store (can be identified by clicking "Details" and under **Source** it says `Chrome Web Store`)
[[images/Enable Web Store Extension.png]]
