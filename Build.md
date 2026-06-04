# Building MMapper

Please reference the [BUILD.md](https://github.com/MUME/MMapper/blob/master/BUILD.md)

## Troubleshooting

### Linux

#### Flatpak

```
sudo apt update && sudo apt install flatpak-builder -y
flatpak-builder --force-clean --user --install-deps-from=flathub --repo=repo --install builddir org.mume.MMapper.json 
flatpak run org.mume.MMapper
```

### macOS

We do not use `brew` qt6 and qtkeychain because it pulls in unnecessary dependencies like D-bus.

### Windows