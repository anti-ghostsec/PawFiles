# Files

A file manager for Android that never goes online. It is a fork of [Material Files](https://github.com/zhanghai/MaterialFiles) by Hai Zhang with every network feature taken out.

From Material Files it keeps Material Design, root and Shizuku support, archives (zip, 7z, tar and more), symbolic links, permissions and SELinux contexts, and themes with a true-black night mode.

## What's different

- **No network.** FTP, SFTP, SMB, WebDAV and the FTP server are gone, along with their libraries. The app has no internet permission, and every release build fails if one creeps back in.
- **No crash reports, analytics or logs.** Firebase is removed, and release builds strip all logging, native libraries included.
- **No backups.** Settings and bookmarks never go to cloud backups or device transfers.
- **Its own app.** It's called "Files" (`io.github.files.app`), so it installs next to Material Files.

## Download

Every push to `main` publishes `files-android.apk` as the [latest release](https://github.com/anti-ghostsec/PawFiles/releases/latest). The signing certificate's SHA-256 is in `release-cert.sha256`.

## License

GPL-3.0, like Material Files. Material Files is copyright © 2018 Hai Zhang and contributors. This fork isn't made or endorsed by them, so please don't send them reports about it.
