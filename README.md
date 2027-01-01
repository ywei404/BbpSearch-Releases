# BbpSearch · Series Observatory

**[Version 10.2.0](https://github.com/ywei404/BbpSearch-Releases/releases/tag/v10.2.0)** · [All releases](https://github.com/ywei404/BbpSearch-Releases/releases)

BbpSearch uses PSLQ to search for BBP series and rechecks candidates at higher precision. Searches run locally. A successful numerical check still requires a separate analytic proof.

## Quick start

For a first search, download [BbpSearch.html](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch.html) and open it in a modern browser. Enter `pi`, base `16`, length `8` and degree `1`. Leave the limits on **Auto** and select **Start search**.

For the native desktop with a bundled .NET 10 runtime, choose a portable archive below. Extract the entire archive to a writable local folder outside cloud sync. The app stores your work in `Workspace` beside the launcher.

| Platform | Portable archive | Launch |
| --- | --- | --- |
| Windows x64 | [ZIP](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-10.2.0-Windows-x64-Portable.zip) | Open `BbpSearch.exe` |
| Linux x86-64 | [TAR.GZ](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-10.2.0-Linux-x64-Portable.tar.gz) | Run `./BbpSearch` in the extracted folder |

Both archives include an independent offline HTML edition. The desktop app and browser edition store their data separately.

## Installers and smaller downloads

| Platform | Downloads | Runtime |
| --- | --- | --- |
| Windows x64 | [MSI](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-Setup-x64.msi) · [ZIP](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-Windows-x64.zip) | .NET Desktop Runtime 10 x64 |
| Windows ARM64 | [MSI](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-Setup-arm64.msi) · [ZIP](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-Windows-arm64.zip) | .NET Desktop Runtime 10 ARM64 |
| macOS 13 or later | [Intel and Apple silicon](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-macOS-Intel-AppleSilicon.zip) | .NET Runtime 10 |
| Linux x86-64 | [DEB](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/bbpsearch_10.2.0-1_amd64.deb) · [RPM](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/bbpsearch-10.2.0-1.x86_64.rpm) · [AppImage](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-10.2.0-x86_64.AppImage) | .NET Runtime 10 |
| Linux ARM64 | [DEB](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/bbpsearch_10.2.0-1_arm64.deb) · [RPM](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/bbpsearch-10.2.0-1.aarch64.rpm) · [AppImage](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-10.2.0-aarch64.AppImage) | .NET Runtime 10 |

The native Linux interface uses glibc, ICU, GTK 3, WebKitGTK 4.1 and SQLite 3. Make an AppImage executable before launching it.

## Verify a download

The signed manifest covers 12 application downloads. The two portable archives with bundled runtimes are unsigned. For those two files, compare the SHA-256 digest with the value under **Assets** on the release page.

Download [BbpSearch-Release-Key.asc](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/BbpSearch-Release-Key.asc), [SHA256SUMS.txt](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/SHA256SUMS.txt) and [SHA256SUMS.txt.asc](https://github.com/ywei404/BbpSearch-Releases/releases/download/v10.2.0/SHA256SUMS.txt.asc). Check the full key fingerprint against an independently trusted copy before importing it.

BbpSearch Release Signing · `895D B60A DE5F 3E7E BD47  4781 B053 4CD8 F4A1 93F4`

```sh
gpg --show-keys --fingerprint BbpSearch-Release-Key.asc
```

Once the fingerprint matches, verify the manifest.

```sh
gpg --import BbpSearch-Release-Key.asc
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
```

After verification, compare your file with its entry in `SHA256SUMS.txt`. Use `Get-FileHash -Algorithm SHA256` on Windows, `shasum -a 256` on macOS or `sha256sum` on Linux, followed by the file path.

GitHub generates two source archives from this distribution repository. They contain the release documentation. Download the application from the links above.
