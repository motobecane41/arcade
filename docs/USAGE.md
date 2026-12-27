# Using Harbour Arcade

The launcher follows the Sailfish display language. It uses French for French
locales and English otherwise. Each game manages its own language.

## Install and play a game

1. Swipe through the carousel or tap a neighboring card.
2. Select a game and tap **Install**. If the repository is private, enter a
   fine-grained GitHub token with read-only **Contents** access to that
   repository and tap **Download**.
3. Arcade checks the file size and SHA-256 checksum. Confirm installation
   on the phone, then return to Arcade and tap **Play**.

If you already have the exact RPM listed in the catalog, save it in
`Downloads` and tap **Open RPM**. If Sailfish asks you to use the file
manager, open the verified file in `Downloads/Harbour-Arcade`.
The **Source** link opens the game's repository.

The carousel shows available games even when none are installed. Refreshing
the catalog downloads metadata only. You can browse cached cards and launch
installed games offline.

## Add a game from GitHub

1. Open the pull-down menu and select **Manage apps** → **Add an app**.
2. Enter `owner/repository` or `https://github.com/owner/repository`.
   Enter a read token if the repository is private.
3. Tap **Find games** and select a card. Arcade lists compatible aarch64
   RPMs from the latest published release and skips games already listed.
4. Tap **Install** on the new card. Stay on that card to reuse the token
   for the first download.

Arcade remembers the repository across restarts. Only install games from
sources you trust.

## Adjust touch controls

Open **Control settings** from the pull-down menu. Try moving the joystick
and pressing the fire button at the same time. The central square shows
the stick dead zone. The pink circle shows where the fire button responds.

| Setting | Range | Default |
| --- | --- | --- |
| Stick dead zone | 5–50% of stick radius | 25% |
| Button touch radius | 100–175% of visible radius | 150% |

Arcade saves each slider when you release it. Tap **Reset** to restore the
defaults. Restart the game to apply changes. Games with two fixed touch
zones keep their midpoint.

## Update or remove games

Open **Manage apps** to compare installed RPMs with the latest releases on
GitHub. The list includes the launcher and installed games, including games
you added yourself.

- If access fails, check the repository on the card, enter a read token
  and tap **Check again**. Arcade keeps each app's token in memory until you
  leave the page. Apps in the same repository can use different tokens.
- Long-press a card and select **Update**, or tap **Update all apps**.
  Review the names and versions, then tap **Install**. If a repository is
  unavailable, Arcade offers only packages it could verify.
- To uninstall a game, long-press its card and confirm **Remove**. The card
  remains available for reinstallation. Arcade cannot uninstall itself.

You can cancel during the download. Arcade checks file hashes, package
identities and installed versions before asking PackageKit to install the
updates. Sailfish may require authorization. Arcade checks the result
against the RPM database. Restart the launcher after updating it. Reopen
**Manage apps** to check again.
