# First Launch and Game Installation

Choose the supported edition, CDN region, and game language in the launcher. The launcher downloads or updates only the selected language and blocks Play until that language's files are ready.

WolkaraForever does not distribute game data. It does not alter the original executable; imported application data remains hash-verified input to the local runtime.

## First launch

![WolkaraForever home screen with Game Edition, Add-On Manager, Voice & Input Manager, Performance Manager, and UI Manager cards](https://raw.githubusercontent.com/jklock/wolkaraforever/main/docs/screenshots/launcher-home.jpg)

1. Open **WolkaraForever** and choose **Forever**.
2. Select the CDN region and game language you intend to use.
3. Choose **Install** and keep the app foregrounded while it downloads and verifies the client.
4. Choose **Play** only when it is available. Memory preparation may take several minutes; keep the app foregrounded and allow the private tunnel if asked.
5. Sign in only with your own account inside the game.

Changing game language updates both game text and audio locale settings. If the installed files belong to another language, the launcher requires a language update before Play. It never changes the account's login region, binding settings, add-ons, or other unrelated game configuration.

If startup stalls, reopen the app rather than deleting it. Deleting the app removes downloaded data and enrollment state; **Settings → Technical details** gives the actionable reason for a failed readiness check.

**Source of truth:** [using the launcher](https://github.com/jklock/wolkaraforever/blob/main/docs/USING_WOLKARAFOREVER.md) and [launcher design](https://github.com/jklock/wolkaraforever/blob/main/development/technical/WOW_LAUNCHER.md)
**Last reviewed:** 2026-10-30
