# Clicker Ore Resources

Public images for Clicker Ore that Steam has to fetch from a URL: the Steam Inventory item icons of the in-app
purchases. Same layout as `Button-Islands-Resources`.

Files are served from
`https://raw.githubusercontent.com/Tiny-Depth-Studio/Clicker-Ore-Resources/main/<path>`,
which is the value to put in the item definition's `icon_url` / `icon_url_large`.

## Files

| Path | Contents |
| --- | --- |
| `InAppPurchase/Currency/StoreDiamonds_1..6.png` | diamond pack icons |
| `InAppPurchase/Currency/StoreDungeonKeys_1..3.png` | dungeon key pack icons |
| `InAppPurchase/Package/SmallCurrencyPackage.png`, `BigCurrencyPackage.png` | currency package icons (same image today) |
| `InAppPurchase/Package/Premium.png` | premium package icon |

PNG, square, transparent. A file name is part of a live Steam item definition: never rename or delete a file that an
item definition still points at, or Steam shows no icon.

Only art the studio owns goes here; Unity Asset Store pack art must not be committed to this public repository.
