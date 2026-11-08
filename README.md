# photo-theft-wordpress-embed

## Use it when

You run a site for photographers whose work is copied and want a face search or detector right on the page: Portrait photographers can check where their subjects' images are reused without permission.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

A single-file plugin that adds two shortcodes, `[face_search_widget]` and `[ai_detector_widget]`, plus a settings page for your referral code. Output is escaped and the code is restricted to letters, digits, dash and underscore.

## Quick start

1. Copy the folder into `wp-content/plugins/` and activate it.
2. Settings, then FaceSeek widgets: enter your referral code.
3. Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

Hosted face search from FaceOnLive: https://faceonlive.com/face-search-online/. This repo is the roll-your-own approach.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Early. It does what is described here and little else.
