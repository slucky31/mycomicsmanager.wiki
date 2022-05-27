# Installation Client Compass


# Exploitation de la base

## Remplir un champ par un autre

Exemple : Remplir les champs Titres vides par la valeur du champ EbookName

```
use ComicsDb
db.Comics.updateMany({Title:""}, [{"$set" : {"Title": "$EbookName"}}])
```

