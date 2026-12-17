# Format des données actuelles et migration

## 5. Données actuelles et comment les récupérer
- Aujourd'hui, toutes les données (stock, appareils, attributions, historique, commentaires types, alias QR) sont **un seul document JSON** stocké dans Upstash Redis, compressé. On le lit via l'API de l'appli web.
- Forme du document :
  ```
  {
    stock: { "<ligne de stock>": quantité },
    devices: { "<S/N>": { serial, kind, model, exactModel, modelName, productId, status, holder, note, events[] } },
    loans: [ { id, name, date, items[], serials[], pickedUpAt, note } ],
    history: [ { id, date, category, delta, recipient, details[], note, by } ],
    modelAliases: { "<NOM QR COMPACT ou #RÉFÉRENCE>": "<modèle>" },
    notePresets: [ "phrase", ... ]
  }
  ```
- **Pour migrer** : exporter ce JSON une fois (Claude Code, dans le projet de l'appli web, peut le faire), le convertir en fichiers CSV ou Excel (un par liste, voir 6.1), puis les importer dans les listes SharePoint. Ne pas coller de vraies données personnelles dans une conversation sans nécessité.
