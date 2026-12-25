A keyboard-first bar, dock and launcher in place of the Windows taskbar. For 64-bit Windows 11. What it does and its shortcuts are in the [README](https://github.com/patrickyong/Veloce#readme).

**Install:** download `veloce-installer.exe`, open Command Prompt **as administrator** and run:

```bat
cd /d "%USERPROFILE%\Downloads"
start /wait "" veloce-installer.exe install veloce --yes
```

**Already have veloce?** Use `update veloce` instead of `install veloce --yes`. There are no automatic updates.

**Remove:** the same with `uninstall veloce`.

- The installer is not code-signed, so Windows SmartScreen will warn you.
- Use the commands, not a double-click: the installer's window is WinRust's and does not offer veloce.
- Do not install veloce together with topbar, WinRust's own bar.
- If WinRust is already installed, this turns its automatic updates off: they would bring back an installer without veloce.
