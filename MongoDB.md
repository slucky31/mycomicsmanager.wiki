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

## Rercher les doublons sur le champs EbookName

```
use ComicsDb
db.Comics.aggregate(
    { $group: { 
        // Group by fields to match on (a,b)
        _id: { EbookName: "$EbookName" },

        // Count number of matching docs for the group
        count: { $sum:  1 },

        // Save the _id for matching docs
        docs: { $push: "$EBookName" }
    }},

    // Limit results to duplicates (more than 1 match) 
    { $match: {
        count: { $gt : 1 }
    }}
)
```
## Rechercher/Remplacer dans un champ

Dans les enregistrements en erreur, remplacer pdf par cbz dans le champ EbookName
```
use ComicsDb
db.Comics.updateMany(
  { ImportStatus: 500 },
  [{
    $set: { EbookName: {
      $replaceOne: { input: "$EbookName", find: "cbr", replacement: "cbz" }
    }}
  }]
)
```