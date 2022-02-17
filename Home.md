## Estates

* Liste de biens immobiliers :
```http request
GET /api/estates/
```
### Paramètres de la requête

* #### Localisation par coordonnées géographiques

| Paramètre  | Type     | Description                                               | Exemple                       |
|:-----------|:---------|:----------------------------------------------------------|:------------------------------|
| `location` | `array`  | **Requis**. Coordonnées latitude,longitude                | `location=5.131365,46.212796` |
| `range`    | `number` | **Facultatif**. Rayon de recherche en mètres (défaut 500) |                               |

* #### Filtres de recherche

| Paramètre                       | Type     | Description                          | Détails                      |
|:--------------------------------|:---------|:-------------------------------------|:-----------------------------|
| `type_bien`                     | `array`  | Type de bien immobilier              | [voir annexe](#type-de-bien) |
| `nombre_pieces_principales_min` | `number` | Nombre minimum de pièces principales |                              |
| `nombre_pieces_principales_max` | `number` | Nombre maximum de pièces principales |                              |
| `valeur_fonciere_min`           | `number` | Prix minimum                         |                              |
| `valeur_fonciere_max`           | `number` | Prix maximum                         |                              |
| `surface_reelle_bati_min`       | `number` | Surface bâti minimum                 |                              |
| `surface_reelle_bati_max`       | `number` | Surface bâti maximum                 |                              |
| `surface_terrain_min`           | `number` | Surface terrain minimum              |                              |
| `surface_terrain_max`           | `number` | Surface terrain maximum              |                              |
| `limit`                         | `number` | Limiter le nombre de résultats       |                              |

### Exemple de requête

```http request
GET /api/estates/?location=5.131365,46.212796&range=200&type_bien=1,1,0,0&nombre_pieces_principales_min=3&valeur_fonciere_max=250000
```

## Annexes

### Type de bien

| Maison | Appartement | Local Commercial, Indus... | Terrain |
|:-------|:------------|:---------------------------|:--------|
| 1      | 1           | 1                          | 1       |

#### Exemple
pour sélectionner uniquement les maisons et les appartements
```http request
&type_bien=1,1,0,0
```