Welcome to the WALC wiki!

# Frequently Asked Questions

### How do I enable Microphone and Camera in Snap Version of WALC?

You can enable all required permission from Snap Store.

1. Go to Snap Store
2. Search `WALC`
3. Open `WALC` Page
4. Click `Permissions` Button under WALC Title
5. Enable all Permissions
6. Click `Close`
7. Restart `WALC`
8. Done!

### I see blocks instead of characters in some of the dialog boxes (e.g. Exit Dialog), How to fix this?

This issue is related to SnapCraft Font Cache as defined [here](https://github.com/electron-userland/electron-builder/issues/5217#issuecomment-700707564) and [here](https://forum.snapcraft.io/t/snapped-app-not-loading-fonts-on-fedora-and-arch/12484/17), try clearing the font cache and restart WALC.

```
sudo rm /var/cache/fontconfig/*
rm ~/.cache/fontconfig/*
fc-cache -r 
```