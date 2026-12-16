# GREELY CHESS

**Version:** 1.0.0  
**Platform:** GitHub Pages / modern browsers / installable PWA

GREELY CHESS is a responsive chess web app with:
- Local two-player chess on one device.
- A built-in lightweight bot with three selectable strengths.
- Legal move validation, check/checkmate, stalemate, promotion, castling and en passant through chess.js.
- Move history, board flip, undo, resign, draw status and configurable chess clocks.
- Installable PWA shell and service-worker caching for repeat offline use.
- Optional online friend rooms using Firebase Realtime Database.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **GitHub Actions**.
3. The workflow in \`.github/workflows/pages.yml\` publishes the site after pushes to \`main\`.
4. Open the Pages URL shown by GitHub after the workflow succeeds.

## Online rooms (Firebase setup required)

Online multiplayer is optional; local and bot games do not need a backend.

1. Create a Firebase project and register a Web app.
2. Create a **Realtime Database**.
3. Enable **Authentication → Sign-in method → Anonymous**.
4. Copy the web app's API key, database URL, project ID and app ID.
5. In GREELY CHESS choose **Online Friends → Online Setup** and enter those values.

**Security note:** The current online room implementation is a starter integration. Before opening it to the public, add authenticated room membership checks and rate limits to your Realtime Database rules. Do not use public \`.read: true\` / \`.write: true\` rules. The client configuration is not a secret, but database rules are essential.

## Offline use

Open the site once while online so the app shell and chess.js can be cached by the service worker. Then local two-player mode and the built-in bot can work offline on browsers that support service workers. Online rooms need internet.

## Known scope of 1.0.0

- Bot strength is a lightweight in-browser heuristic, not Stockfish tournament strength.
- Online play is a Firebase starter feature and requires project configuration.
- The APK is not built by this repository yet; the PWA can be installed from a supported Android browser. A dedicated Android package can be added as a separate release workflow.
