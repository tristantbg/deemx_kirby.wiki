### Les url de type de documents :
```/data/types/${id}```

Ex :
```
/data/types/event
/data/types/publication
/data/types/about
/data/types/footer
```

### Filtrage des url `/data/types/...` :

#### Par date de fin et de début :
```
/data/types/${id}?start_at=${parsable_date}&end_at=${parsable_date}
```

- `start_at` et `end_at` doivent être parsables :
  - `01/12/2018`
  - `2018-12-01`
  - `01.12.2018`
  - `Tue, 01 Jan 2019 15:23:56 UTC +00:00`
- `start_at` doit être inférieur à `end_at`

Si ces conditions ne sont pas remplies, le serveur retournera uniquement un réponse contenant une clé `error`, précisant l'origine de l'erreur

#### Par mois/année :
```
/data/types/${id}/on/${month}/${year}
```
- `month` doit être compris dans ` ["january", "february", "march", "april", "may", "june", "july", "august", "september", "october", "november", "december"]`
- `year` doit être compris entre l'année en cours (2019) et 1990

#### Par mot clés (fulltext) :

```
/data/types/${id}/search/${keyword}
```

#### Par tag :

```
/data/types/${id}/tagged_with/${tag}
```

#### Pagination :

```
/data/types/event?page=${page}&per=${per}
```

La pagination peut se cumuler à chaque url précédemment indiquée


#### Url d'un item :
```/data/items/:id```

####
Les objets medias sont branchés sur imgix pour le moment; les urls peuvent être recomposées comme suit :

`https://ccs-assets.imgix.net/${media.key}?w=300&h=300&fit=crop`
