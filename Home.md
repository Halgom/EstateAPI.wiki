## Estates

* Liste de biens immobiliers :
```http request
GET /api/estates/
```
### Paramètres de la requête

* #### Localisation par ville

| Paramètre | Type     | Description                         |
|:----------|:---------|:------------------------------------|
| `city`    | `string` | **Requis**. La ville de recherche   |
| `street`  | `string` | **Facultatif**. La rue de recherche |

* #### Localisation par coordonnées géographiques

| Paramètre  | Type     | Description                                               | Exemple                       |
|:-----------|:---------|:----------------------------------------------------------|:------------------------------|
| `location` | `array`  | **Requis**. Coordonnées latitude,longitude                | `location=5.131365,46.212796` |
| `range`    | `number` | **Facultatif**. Rayon de recherche en mètres (défaut 500) |                               |

* #### Filtres de recherche

| Paramètre    | Type     | Description                          | Détails                       |
|:-------------|:---------|:-------------------------------------|:------------------------------|
| `typeId`     | `number` | Type de bien immobilier              | [voir annexe](#code-mutation) |
| `mutCode`    | `number` | Nature de la transaction             | [voir annexe](#type-de-bien)  |
| `nbRoomsMin` | `number` | Nombre minimum de pièces principales |                               |
| `nbRoomsMax` | `number` | Nombre maximum de pièces principales |                               |
| `priceMin`   | `number` | Prix minimum                         |                               |
| `priceMax`   | `number` | Prix maximum                         |                               |
| `areaMin`    | `number` | Surface bâti minimum                 |                               |
| `areaMax`    | `number` | Surface bâti maximum                 |                               |
| `limit`      | `number` | Limiter le nombre de résultats       |                               |

### Exemple de requête

```http request
GET /api/estates/?location=5.131365,46.212796&range=200&areaMin=70&nbRoomsMin=3&limit=20
```

## Annexes

#### Code mutation

| Nombre | Valeur                               |
|:-------|:-------------------------------------|
| `1`    | `Adjudication`                       |
| `2`    | `Echange`                            |
| `3`    | `Expropriation`                      |
| `4`    | `Vente`                              |
| `5`    | `Vente en l'état futur d'achèvement` |
| `6`    | `Vente terrain à bâtir`              |

#### Type de bien

| Nombre | Valeur                                     |
|:-------|:-------------------------------------------|
| `1`    | `Maison`                                   |
| `2`    | `Appartement`                              |
| `3`    | `Dépendance`                               |
| `4`    | `Local industriel. commercial ou assimilé` |
