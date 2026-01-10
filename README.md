# Who is your teen really talking to?

Teens get friend requests from people with attractive photos. Show them how to check where a photo comes from.

| | |
|---|---|
| Kind | Express server |
| Widgets | AI and deepfake detector widget |
| Audience | parents of teenagers |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

1. `npm install`
2. `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Behaviour

A tiny Express app that renders the page with the widgets, plus `/health`. `widgetHtml()` is exported so you can reuse it in your own templates.

## Limits

- If you add helmet or a CSP, allow https://www.faceseek.online for scripts.
- The referral code is stripped to letters, digits, dash and underscore before it reaches the page.

## Links

- For a managed version of this, see FaceOnLive's face search: https://faceonlive.com/face-search-online/
- Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).
