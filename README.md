<img src="logo.png" alt="SplashOS" align="right" width="128" /> SplashIcons
======

The icon theme of SplashOS. It is a fork of the
[WhiteSur icon theme](https://github.com/vinceliuice/WhiteSur-icon-theme) by
Vince Liuice, who drew almost all of these icons. If you like them, please
support [the original project](https://github.com/vinceliuice/WhiteSur-icon-theme#donate).

![Preview](preview.png)

## What is different from WhiteSur

- The theme is named `SplashIcons` (`SplashIcons-light`, `SplashIcons-dark`).
- The SplashOS logo replaces the Apple logo (`start-here`), and there is a
  `distributor-logo-splashos` icon.
- WhiteSur's "alternative" icons are always used, in place of the ones that
  imitate the macOS apps (Finder, App Store, ...). The options
  `--alternative` and `--kde-plasma` are gone.
- Icons the theme does not have come from Adwaita.

The icons of the SplashOS apps (`com.splashos.*`) are drawn for this theme; the
ones the apps install themselves are for other themes. `Clock-face` and
`Calendar-face` are the icons without hands and date, which SplashShell draws.
The Clock app needs the same `Clock-face` in its `data`.

## Install

```
./install.sh                          # ~/.local/share/icons
sudo ./install.sh                     # /usr/share/icons
gsettings set org.gnome.desktop.interface icon-theme SplashIcons
```

`./install.sh --help` shows the options, such as other folder colors and
bolder panel icons.

On SplashOS it is the package `splash_icons`: the build script is in
[BuildScripts](https://github.com/MVDW-SplashOS/BuildScripts). For a new
release, change `VERSION` and push; the GitHub Action publishes the tarball.

## Taking over changes from WhiteSur

```
git remote add upstream https://github.com/vinceliuice/WhiteSur-icon-theme.git
git fetch upstream && git merge upstream/master
```

## License

GPL-3.0, as WhiteSur; see [COPYING](COPYING) and [AUTHORS](AUTHORS). Names and
logos of other products in the icons belong to their owners.
