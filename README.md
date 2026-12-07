# Blocs du site spanishwithalba.com

Les fichiers de `blocs/` sont chargés en direct par le site Systeme.io, via le CDN jsDelivr :
`https://cdn.jsdelivr.net/gh/Bjoorn31/spanishwithalba-blocs@main/blocs/<fichier>`

- **`blocs/`** : le contenu réel de chaque bloc (HTML + CSS + JS). Une modification fusionnée sur `main` apparaît sur le site en 1 à 2 minutes.
- **`chargeurs/`** : le petit code à coller **une seule fois** dans le bloc « Code HTML » de Systeme.io correspondant.
- **`.github/workflows/purge-jsdelivr.yml`** : vide le cache jsDelivr de tous les blocs à chaque push sur `main`, sur demande (workflow_dispatch) et, par sécurité, toutes les heures.
- Les chargeurs utilisent `fetch(..., {cache:'no-cache'})` : le navigateur des visiteurs vérifie à chaque visite s'il y a une nouvelle version (réponse 304 très légère sinon).

Revenir en arrière : recoller dans Systeme.io le contenu complet du bloc (dépôt privé `conversation`) à la place du chargeur.

| Bloc | Page | Chargeur |
|---|---|---|
| `06-faq.html` | Accueil FR (`/`) | `chargeurs/06-faq.html` |
