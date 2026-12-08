# Ozicast — Google Cast Styled Media Receiver

Assets for Ozicast's Styled Media Receiver on Google Cast. This folder is meant
to be served as-is over HTTPS; the CSS references every other file by relative
path.

## Contents

| File                             | Purpose                                                       |
| -------------------------------- | ------------------------------------------------------------- |
| `cast-receiver.css`              | The stylesheet registered in the Cast Developer Console.      |
| `logo.png`                       | 512×128, transparent. Ink tonal-disc ogene badge + wordmark.  |
| `splash.png`                     | 512×512, transparent. Centered ogene + `OZICAST`, idle/load.  |
| `watermark.png`                  | 114×114 (@2x → 57×57). Faint corner mark during playback.     |

## Hosting

Serve the whole folder from any HTTPS origin — GitHub Pages, Cloudflare Pages,
Netlify, or an S3 + CloudFront bucket all work. All four files must be at the
same URL prefix; the stylesheet references the PNGs with relative paths.

Example GitHub Pages layout:

```
https://<user>.github.io/<repo>/cast-receiver.css
https://<user>.github.io/<repo>/logo.png
https://<user>.github.io/<repo>/splash.png
https://<user>.github.io/<repo>/watermark.png
```

Set `Access-Control-Allow-Origin: *` on the CSS if your host doesn't by
default (GitHub Pages does).

## Registering the receiver

1. Go to the [Google Cast Developer Console](https://cast.google.com/publish)
   and pay the one-time $5 registration fee if you haven't already.
2. **Add new application** → **Styled Media Receiver**.
3. Paste the HTTPS URL of `cast-receiver.css`.
4. Use the **Preview** button to verify the look at 1280×720 and 1920×1080
   before publishing.
5. **Publish** the receiver. Copy the Application ID (looks like `ABCDEF12`).
6. Replace `CastMediaControlIntent.DEFAULT_MEDIA_RECEIVER_APPLICATION_ID` in
   `app/src/main/java/com/ozi/podcast/playback/cast/CastOptionsProvider.kt`
   with the new ID string.
7. Rebuild and cast — the TV should show Ozicast branding instead of the
   generic Chromecast receiver.

## Styling notes

The Styled Media Receiver only exposes a handful of CSS hooks. The layout,
control positions, artwork crop, and typography scale are fixed by Google —
this CSS controls only:

- `.background` — full-screen backdrop (Warm Paper radial gradient).
- `.splash` — image shown while loading / idle.
- `.logo` — small persistent logo overlay.
- `.progressBar` — playback progress line (Rust `#B85C3B`).
- `.watermark` — faint corner mark during playback.
- `body` — font family and base text color (Inter, `#1A1613`).

If you need finer control (chapter art on the TV, custom controls, branded
error states), that requires a full **Custom Receiver** — a hosted HTML/JS
CAF app — which is several orders of magnitude more work. Not on the roadmap.

## Font

Receiver text (episode title, podcast name, timestamps) uses **Inter**
(SIL Open Font License), loaded with `@import` from Google Fonts, so no
font file is hosted here. It was chosen over the app's Google Sans Flex to
avoid publicly redistributing a proprietary font, and over Manrope and
Fraunces for legibility at TV viewing distance.

The `OZICAST` wordmark inside `logo.png` and `splash.png` is a rendered
image, so it isn't affected by the CSS font.
