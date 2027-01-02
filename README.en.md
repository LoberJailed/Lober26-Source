# Lober26 · jinsb Sources

[Русский](README.md) · English · [Website](https://loberjailed.github.io/Lober26-Source/en.html)

In jinsb, go to **Sources → +** and paste this URL for English descriptions and settings:

```text
https://loberjailed.github.io/Lober26-Source/stable-en.json
```

All five packages are free in Community. For Premium (250 RUB), contact [@Lober26](https://t.me/Lober26). To use Premium in English, append `?lang=en` to your personal URL. Keep the link private. The original URL uses Russian.

The English and Russian sources use the same package IDs. Choose one language per source. If an installed tweak still shows Russian settings, reinstall it from the English source.

## DuoBar Ring and Capsule 1.2.0

![Ring and Capsule at 10% and 68% charge](preview.png)

You can enable one style or both: only one style is active at a time, and the other takes over automatically if the active style is disabled. Both show battery level, Wi-Fi and cellular signal. Each style saves its own settings. To update, disable both styles, refresh Sources, install your preferred style, restart jinsb, tap **Inject**, then enable the style.

- Adjust size from 70% to 130% in 5% steps. Available space limits the size. Hiding the percentage also hides the charging symbol.
- Follow Dynamic Island with a 0–16 pt gap (default: 6 pt). If iOS does not expose the island edge, the gap is measured from the signal icons. The latest movement changes still need testing on an iPhone.
- Shift the indicator up to 40 pt left or right in 1 pt steps. Locking its horizontal position stops it from following Dynamic Island. The expanded island may cover it.
- Without Wi-Fi, DuoBar uses the system network label when available. Otherwise, it can show LTE, 4G or 5G whenever there is a cellular signal, even if mobile data is off. The 4G and 5G options only change the text.
- Charge turns yellow in Low Power Mode. Capsule fills around the full contour with a gap for the network dots and a rounded leading edge.
- With two SIM cards, the second SIM adds a second row of four dots below the first row. You can turn this off with Show second SIM.

DuoBar needs an active jinsb session and a visible, compatible status bar. For troubleshooting, look for `DuoBar:` in the log. Disable both styles to restore the system icons. Inspired by [DuoBar by 34306](https://github.com/34306/DuoBar).

## 2nd Clock Fix 1.0.0

Keeps the time and date at consistent sizes across apps. Enable the 2nd two-line clock and set matching time and date sizes in both tweaks.

## AniTime 0.1.3

Animated characters display the time on the Lock Screen. Seconds are on by default. Choose animated or static digits, 12- or 24-hour time, size, position and animation speed. Keep jinsb running in the background for the clock to update. Adapted for jinsb from AniTime by yan.

## DockPlus 0.1.1 Beta

Choose 4–8 slots (default: 5) and an icon size of 50–120%, subject to available space. SpringBoard handles spacing. Disable Dock5 and other Dock layout tweaks first. Drag apps into the Dock manually. Remove extra icons before reducing capacity and leave at most four before disabling DockPlus. The latest fifth-icon fix still needs testing on an iPhone.
