# FileLens Downloads

FileLens adds artwork thumbnails and a larger Preview pane to Windows File Explorer. It renders files on your PC.

[Download the latest Windows installer](https://github.com/joy1431012/FileLens-Downloads/releases/latest)

## Install and use

1. Open **Releases** and download the setup EXE or ZIP under **Windows downloads**.
2. On Windows 10 or 11 x64, run the setup EXE. If you downloaded the ZIP, choose **Extract All** first. Setup requires administrator permission to register the Explorer extension.
3. Close and reopen File Explorer. Choose **View > Large icons** to see thumbnails.
4. If the Preview pane is hidden, press **Alt + P**. Select a file to view its larger preview.

FileLens supports PSD, PSB, PDF-compatible AI, EPS, EPSF, PDF, SVG, SVGZ, TTF, OTF, TTC, OTC, WOFF, and WOFF2. Photoshop files need a usable saved composite. PDF previews show the first page.

For v1.2.1, Windows SmartScreen may display **Unknown publisher** because the installer is unsigned. Compare the downloaded file to the [SHA-256 checksums](SHA256SUMS.txt). [Microsoft's SmartScreen guidance](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)

To uninstall, open **Settings > Apps > Installed apps**, choose **FileLens**, and select **Uninstall**.

## Third-party components

The release includes the Ghostscript 10.08.1 corresponding source archive. See [third-party notices](THIRD-PARTY.txt) for the bundled components and their licenses.
