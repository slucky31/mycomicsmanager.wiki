## Changer les extensions de fichiers

ZIP en CBZ
```
rename 's/\.zip$/\.cbz/' *.zip
```

RAR en CBR
```
rename 's/\.rar$/\.cbr/' *.rar
```

## Déplacer des fichiers en fonction de leur taille
Source : [https://ostechnix.com/find-files-bigger-smaller-x-size-linux/](https://ostechnix.com/find-files-bigger-smaller-x-size-linux/)

```
find . -type f -size +5M -size -50M -exec mv -t ../tmp {} +
```

## Rechercher un fichier en case non sensitif et afficher sa taille
```
find . -type f -iname "*<search>*" -exec du -sh {} \;
```