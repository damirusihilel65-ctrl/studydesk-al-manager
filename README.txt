StudyDesk PWA package

This package is prepared to be hosted as a secure HTTPS website (for example, Cloudflare Pages). Once hosted:
- Android: open the URL in Chrome, use the browser menu, then Install app / Add to Home screen.
- iPhone: open the URL in Safari, tap Share, then Add to Home Screen.

Important:
- Do not open index.html directly with file:// if you want PWA installation/offline caching; service workers require HTTPS (or localhost).
- Current StudyDesk data is stored in the browser on each device. This package does NOT add login or cross-device cloud sync. That requires a cloud database/auth setup as a separate stage.
- Export a backup from StudyDesk before switching devices or clearing browser data.
