# Convo — messaging app demo

A responsive, WhatsApp-inspired messaging interface built with vanilla HTML, CSS, and JavaScript. No build step or external service credentials are required.

## Run locally

Open `index.html` in a browser, or serve this directory with any static web server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Included in this prototype

- Responsive chat list with search and All / Unread / Favorites / Groups filters
- Persistent conversations and messages using browser local storage
- Send messages, simulated replies and typing indicators
- New-chat contact picker
- Image and file attachments (images are stored locally in the browser)
- Emoji picker, voice-message placeholder, message reactions via right-click
- Updates/status interface, pinned conversation banner, read indicators
- Voice/video call interface demo, chat search, mute/favorite controls
- Settings panel and dark appearance toggle

This is a front-end demo: calls, delivery, authentication, synchronization, push notifications, and end-to-end encryption are not connected to production services. Do not use it to store sensitive information.
