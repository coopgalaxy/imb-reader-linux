# IMb Reader for Linux: downloads

This repository holds only the release downloads of **IMb Reader for Linux**
(no source code).

**[Download the latest release](https://github.com/coopgalaxy/imb-reader-linux/releases/latest)**

IMb Reader reads the USPS Intelligent Mail barcode (IMb) in a photo of mail
and shows every field. It's from the creators of
[Barcode Inspector](https://getbarcodeinspector.com/).

- **Install:** download `imb-reader-<version>-x86_64.flatpak` (most PCs) or
  `-aarch64.flatpak` (ARM computers) from the release, then open it in your
  Software app or run `flatpak install --user <file>`. On Ubuntu, IMb Reader
  is coming to the Snap Store as `imb-reader`.
- **Support, privacy and license:**
  https://coopgalaxy.github.io/barcode-inspector-support/imb-reader-linux.html
- **Questions:** barcodeinspector@gmail.com

Each release has, per processor (`x86_64`, `aarch64`), an installable
`.flatpak` file and a `.tar.gz` with the same program unpacked (built inside
the GNOME 51 Flatpak runtime), each with a `.sha256` file.

IMb Reader is free to use but not open source; see the license at the link
above. It includes open-source software (OpenCV, libheif, GTK, libadwaita),
each under its own license; the notices are in the app under About.

IMb Reader is an independent app and is not affiliated with or endorsed by
the United States Postal Service.
