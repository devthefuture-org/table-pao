# La Table P·A·O

Générateur hors ligne de passphrase maîtresse fondé sur des **dés physiques** et des scènes **Personnage · Action · Objet** — l'outil des athlètes de mémoire, adossé à une entropie quantifiable.

> *« Un ambassadeur déchire une banane. »* → `ambassadeur-dechire-banane` → 23,3 bits par scène.

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | Le générateur — fichier unique, 100 % local, utilisable hors ligne |
| `methode.html` | La méthode complète : principe, protocole papier, entropie, FAQ |
| `table-pao-imprimable.pdf` | Les trois listes de 216 entrées + mode d'emploi, à imprimer |

## Principe en trois lignes

1. **L'entropie vient du dé** : 3 jets par élément (base 6, codes 111–666), 9 jets par scène, 23,3 bits par scène. Trois scènes ≈ 70 bits — recommandé pour une passphrase maîtresse derrière Argon2id.
2. **La mémoire vient de la scène** : une image mentale absurde retient bien mieux qu'un mot isolé (cf. Blocki, Blum & Datta, [*Naturally Rehearsing Passwords*](https://arxiv.org/abs/1302.5122)).
3. **Le secret vient du tirage, pas de la méthode** (Kerckhoffs) : listes, outil et protocole sont publics sans coût de sécurité. Une « scène fantôme » mémorisée mais jamais écrite protège le papier.

## Sécurité

- Aucune donnée n'est transmise ni stockée : tout vit dans l'onglet, fermer efface tout.
- Le mode « au hasard » utilise `crypto.getRandomValues` en local — secours acceptable, le dé physique reste la référence.
- Ne rejouez jamais un tirage : relancer détruit l'uniformité.
- Ce dépôt ne contient aucun secret et n'en contiendra jamais : n'y committez ni phrase générée, ni papier, ni indice.

## Déployer sur GitHub Pages

```bash
git init && git add . && git commit -m "La Table P·A·O"
git branch -M main
git remote add origin git@github.com:<utilisateur>/table-pao.git
git push -u origin main
```

Puis **Settings → Pages → Source : Deploy from a branch → main / (root)**. Le site est servi sur `https://<utilisateur>.github.io/table-pao/`.

## Licence

Contenu et listes sous [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr), code sous MIT — voir `LICENSE`.
