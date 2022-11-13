# Installation Client Compass


# Exploitation de la base

## Remplir un champ par un autre

Exemple : Remplir les champs Titres vides par la valeur du champ EbookName

```
use ComicsDb
db.Comics.updateMany({Title:""}, [{"$set" : {"Title": "$EbookName"}}])
```

## Ajouter un champ

Exemple : Ajouter le champ ImportStatus à la valeur IMPORTED à tous les enregistrements

```
use ComicsDb
db.Comics.updateMany({}, [{"$set" : {"ImportStatus": 200}}])
```

## Changer le statut suite à des problèmes de conversion WebP

```
use ComicsDb
db.Comics.updateMany({ImportMessage: {$regex:".*La conversion des images en WebP a échoué.*"}}, [{"$set" : {"ImportStatus": 200}}])
```

## Remplir le champ null EbookPath avec la valuer du champ EbookName

```
use ComicsDb
db.Comics.updateMany({EbookPath: null}, [{"$set" : {"EbookPath": "$EbookName"}}])
```