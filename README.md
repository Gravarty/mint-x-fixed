# mint-x-fixed

Fork of Linux Mint's [mint-themes](https://github.com/linuxmint/mint-themes) that ships only the classic **Mint-X** look, kept working on current Cinnamon (6.4) and Ubuntu.

## Contents

- **Mint-X** GTK2/3/4, Cinnamon, Metacity, Xfwm4 and Openbox theme, incl. all color variants. Based on mint-themes 2.4.9. Mint-Y is removed.
- **Linux Mint** Cinnamon theme (the dark default shell theme of the Mint-X era). It was removed upstream in 2024 and is restored here with fixes for Cinnamon 6.4.
- **Mint-X icons**, based on mint-x-icons 1.8.2. Icons redesigned after 1.7.2 are reverted to their 1.7.2 originals, and newly added icons are kept.
- **Additional application icons** taken from Obsidian, only for names that Mint-X does not provide.

## Sources and credits

| Part | Source | Author | License |
|---|---|---|---|
| Mint-X theme, Linux Mint Cinnamon theme | [linuxmint/mint-themes](https://github.com/linuxmint/mint-themes) | Clement Lefebvre and the Linux Mint team | GPL-3.0+ |
| Mint-X icons | [linuxmint/mint-x-icons](https://github.com/linuxmint/mint-x-icons) | Clement Lefebvre and the Linux Mint team, based on Faenza | GPL-3.0+ |
| Additional application icons | [madmaxms/iconpack-obsidian](https://github.com/madmaxms/iconpack-obsidian) | madmaxms, based on Faenza | GPL-3.0 |
| Faenza (base of both icon sets) | [Faenza icon theme](https://www.deviantart.com/tiheum/art/Faenza-Icons-173323228) | Matthieu James (tiheum) | GPL-3.0 |

All changes made in this fork are listed in the commit history.

## Build

```bash
dpkg-buildpackage -b -us -uc
```

The result is a single `mint-x-theme_*.deb`. It replaces the `mint-themes` and `mint-x-icons` packages.
