# Update rclone
[https://pimylifeup.com/raspberry-pi-rclone/](https://pimylifeup.com/raspberry-pi-rclone/)

# Lister les fichiers distants
```
rclone ls gdrive:
```

# Lister les répertoires distants
```
rclone lsd gdrive:
```

# Copier un répertoire de Google Drive vers la librairie
```
rclone copy -P gdrive:<dir> .
```

# Copier un répertoire de la librairie vers Google Drive
```
rclone copy -P <file> gdrive:<dir>
```
