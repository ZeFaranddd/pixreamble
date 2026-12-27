# Pixramble

Pixramble is a browser-based tool that scrambles the pixels of a photo using a secret seed and can hide a text message and files inside the image. The original arrangement can be restored by anyone who has the encoded image and the same seed.

The application is a single HTML file. It has no server, accounts, or installation step.

## Features

- **Pixel scrambling.** Rearranges every pixel in an order determined by the seed.
- **Hidden message.** Stores text of one or more paragraphs inside the image.
- **Hidden files.** Stores any number of files of any type, within the image capacity.
- **Hide only.** Optionally keeps the photo visually intact and only embeds the secret.
- **Local processing.** Photos, messages, and files are never uploaded.

## Usage

### Encode

1. Select **Encode**.
2. Upload a photo.
3. Enter a seed, or generate one with the dice button.
4. Optionally, open **Hide a secret** to write a message or add files.
5. Select **Encode photo**, then **Download PNG**. The file is named `EC_<original name>.png`.

### Decode

1. Select **Decode**.
2. Upload the encoded PNG.
3. Enter the same seed. It is case-sensitive; leading and trailing spaces are ignored.
4. Select **Decode photo**, then **Download PNG**. The file is named `DC_<original name>.png`.
5. If a secret is found, open it to copy the message or download the files.

### Adding to an existing secret

If you encode an image that already contains a secret, using the same seed and adding new content, the old and new content are combined. A different seed cannot read the existing secret and may corrupt it.

## How it works

**Scrambling.** The seed is hashed (cyrb128) to initialize a pseudorandom generator (sfc32). The generator drives a Fisher-Yates shuffle of all pixels. Decoding applies the inverse permutation. Pixel colors are not changed by this step.

**Hiding data.** The message and files are packed together, XORed with a seed-derived stream, and written into the least significant bits of the red, green, and blue channels at seed-derived positions. One bit per channel is used by default. Two bits are used when the content does not fit in one.

## Capacity

The image width and height stay the same. Capacity depends on the number of pixels:

| Photo size  | Approximate capacity |
| ----------- | -------------------- |
| 1920 x 1080 | 1.48 MB              |
| 4000 x 3000 | 8.58 MB              |

File names and a small amount of structural data count toward this limit. Attachments are also limited to 50 MB in total.

## Important notes

- Share encoded images as original PNG files. Compression, resizing, cropping, filters, format conversion, and screenshots will break decoding. In messaging apps, send the image as a document.
- Output is always PNG. The file size is usually larger than the original, especially for JPEG sources and scrambled images.
- Transparent areas are flattened onto a white background.
- Decoding restores the pixel arrangement, not the original file byte for byte. Embedded data causes very slight color changes.
- Very large photos may exceed the memory or canvas limits of some devices, particularly phones.

## Security

Pixramble is **not** a strong encryption tool.

- The hashing, random generator, and XOR masking are not cryptographically secure.
- Short or predictable seeds can be guessed by automated attempts.
- Specialized analysis may detect that data has been embedded.
- A scrambled image keeps the same color distribution as the original.
- There is no integrity check, so damaged data may be returned without a warning.

Do not use it for passwords, identity documents, or other sensitive data. Open hidden files only if you trust the sender.

## Privacy

All processing happens in the browser. The only external request is for web fonts from Google Fonts, so Google receives the usual request information from visitors.

## Running and deployment

To run locally, open `pixramble.html` in a modern browser.

To deploy, rename the file to `index.html` and upload it to any static hosting service, such as GitHub Pages or Netlify. No build step or dependencies are required.

## Compatibility note

Changing the hashing, random generator, shuffle, or data format may make previously encoded images impossible to decode.
