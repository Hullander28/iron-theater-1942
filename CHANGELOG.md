# Changelog

## iron-v17
- Aircraft can no longer sink submarines unless a destroyer is present; submarines still cannot hit aircraft. Battles end when neither side can legally hit the other.
- Guided first game keeps the existing campaign save instead of silently wiping it.
- New Game, Continue Saved, and Guided first game sit at the top of the menu.
- Larger phone tap targets, battle drawer buttons stay on screen, battles pan into the visible map, and Fit no longer stores an unreadably small zoom.
- Custom PWA icons, maskable icon support, and sprite precache so a fresh install works offline.
- Online lobby Copy / Share buttons, Fast AI skip-cutscene toggle, opaque portrait rotate overlay, and a desktop side panel for orders.

## iron-v16
- Continue Saved / Resume no longer crash if a save in local storage is missing or corrupt; they show “No saved game” instead.
- Host / Join / Rejoin / Resume show a clear message if the room server can’t be reached, instead of failing silently.
- Fill the phone screen more reliably in mobile Safari (100dvh), including when the browser chrome is visible.
