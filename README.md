# JPG to PNG

Turn JPG and JPEG photos into PNG files in your browser. No upload, no further quality loss, and a clean copy that is ready for editing or design work.

**[Try the live online demo](https://xnian.app/files/jpg-to-png/?utm_source=github&utm_medium=referral&utm_campaign=jpg_to_png)**

## Run locally

Download this repository, extract it, and serve its directory with Python 3.

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. Keep all repository files together. The application is ready to use without a build step. A current browser is required. Camera and microphone tools require browser permission and a secure origin such as localhost or HTTPS. Video features depend on browser codec support and available memory.

## Source

- index.html contains the English interface.
- app.js contains the readable application logic and bundled dependencies.
- styles.css contains the responsive styling.

## Privacy

Files are processed on your device. The standalone tool contains no analytics or upload endpoint. Demo links open XNian Studio with GitHub referral parameters.

## How to convert JPG to PNG

1. **Add your JPG files.** Drop them on the page or click to choose them. JPEG files with either ending work, and a batch is welcome.
2. **Wait a moment.** Each photo is drawn as a new PNG file. There is nothing to set, because PNG keeps every pixel of what it is given.
3. **Download.** One image downloads on its own. Several arrive together in a ZIP file.

## Frequently asked questions

### Does JPG to PNG make the picture sharper?

No. The JPG has already lost some detail when it was saved, and PNG cannot bring that back. What PNG does is stop any further loss while you edit, resize, or copy the picture.

### Why would I change a JPG into a PNG?

PNG is the better format for editing and design work, because it saves without loss and supports see-through areas. Some programs and websites also ask for PNG when you upload a logo or an icon.

### Is the PNG file larger than the JPG?

Yes, usually several times larger. PNG does not use the lossy compression that makes JPG files small. If size matters more than lossless storage, stay with JPG or run the result through the image compressor.

### Can a JPG become a PNG with a transparent background?

Not with this tool. A JPG has no see-through areas, so the PNG made from it is a full picture. To cut out a background you need an editor.

### Are my photos uploaded?

No. The conversion is done by your browser. Your photos never leave your device, and the new PNG files carry no metadata.

## License

MIT © 2026 MZCretin. See [LICENSE](LICENSE). Bundled dependencies retain their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
