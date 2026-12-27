<img src="images/icon.png" width="96" alt="DockFolder icon">

# DockFolder

![Illustration of a Dock with three app folders, one of them open above its icon](images/banner.jpg)

App folders for the Mac Dock. Free.

Group several apps behind one Dock icon. Click it and the apps open in a small popup beside the Dock.

![Illustration of a crowded Dock with 16 icons, and the same apps grouped into 7 icons](images/before-after.jpg)

## Features

- As many folders as you like, each with its own Dock icon
- Apps, files, folders and web links together in one folder
- Icons drawn from the items inside, or a color and symbol you pick. They update when you finish editing.
- Grid or list popup, with a dot under running apps
- **Quit all** closes a folder's running apps together, and each app can still ask to save
- A keyboard shortcut for each folder
- **Clean Up Dock**: suggests folders for the loose apps in your Dock
- A backup before folders are added to or removed from your Dock, so you can undo it
- No account and no tracking

![The DockFolder window with the settings of a Browsers folder](images/settings.jpg)

![The Clean Up Dock window suggesting a Chat folder and a Utilities folder](images/cleanup.jpg)

## Download

**[Download DockFolder](https://github.com/motareksamir/DockFolder/releases/latest/download/DockFolder.zip)** for macOS 14 or later, on Apple silicon and Intel Macs. It's signed and notarized by Apple.

1. Open the zip and move DockFolder to your Applications folder.
2. Open DockFolder and choose **Clean Up Dock** to group the apps already in your Dock. Or create a folder, add apps and choose **Add to Dock**.
3. Click a folder in the Dock to open it.

See [Releases](https://github.com/motareksamir/DockFolder/releases) for all versions.

## Why not just use a Finder folder?

You can put app aliases in a folder and drag it to the Dock, and that may be all you need. DockFolder adds folders on the apps side of the Dock, icons made from the items inside, dots for running apps, Quit all, keyboard shortcuts and automatic grouping.

## Good to know

- The Dock pictures at the top are illustrations. The two window pictures are screenshots of the app.
- Running apps still appear in the Dock on their own. macOS doesn't let apps change that.
- The Dock restarts for a moment when you add, update or remove a folder.
- DockFolder creates a small app for each folder in `~/Applications/DockFolder`. That's how each folder gets its own Dock icon.
- If you set a keyboard shortcut, a small helper runs in the background to listen for it. It only sees the shortcuts you choose.
- The only thing DockFolder asks the internet for is the latest version number from GitHub, and only if you check for updates or allow automatic checks.
- DockFolder was built with help from Claude, an AI assistant.

## Uninstall

1. In DockFolder, choose **Dock > Remove All Folders from Dock**.
2. Delete DockFolder, `~/Applications/DockFolder` and `~/Library/Application Support/DockFolder`.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/motareksamir/DockFolder/issues).

© 2026 [motareksamir](https://github.com/motareksamir). Free to download and use.
