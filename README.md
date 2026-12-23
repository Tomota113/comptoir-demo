# Comptoir

**La caisse et le stock d'une quincaillerie, assez simples pour s'en servir sans formation.**

Comptoir remplace le cahier ou un logiciel de comptabilité trop compliqué dans une quincaillerie malienne. Le menu tient en six mots : Vendre, Argent, Dettes, Articles, Arrivages, Plus.

![Une vente du début à la fin : recherche avec une faute, prix de gros, prix discuté, encaissement, reçu](captures/une-vente.gif)

## Essayer

La démonstration ouvre une boutique inventée sur votre ordinateur : 47 articles, 8 clients, des ventes et des dettes d'exemple. Elle marche sans Internet, et rien n'est envoyé ailleurs.

| Votre ordinateur | Fichier |
|---|---|
| Windows 10 ou 11 (64 bits) | [Comptoir-Demo-Windows.exe](https://github.com/Tomota113/comptoir-demo/releases/latest/download/Comptoir-Demo-Windows.exe) |
| Mac avec puce Apple (M1 et suivantes) | [Comptoir-Demo-Mac-Apple-Silicon.tar.gz](https://github.com/Tomota113/comptoir-demo/releases/latest/download/Comptoir-Demo-Mac-Apple-Silicon.tar.gz) |
| Mac avec processeur Intel | [Comptoir-Demo-Mac-Intel.tar.gz](https://github.com/Tomota113/comptoir-demo/releases/latest/download/Comptoir-Demo-Mac-Intel.tar.gz) |
| Linux 64 bits (Ubuntu 22.04, Debian 12 ou plus récent) | [Comptoir-Demo-Linux.tar.gz](https://github.com/Tomota113/comptoir-demo/releases/latest/download/Comptoir-Demo-Linux.tar.gz) |

Une page s'ouvre dans le navigateur en moins d'une minute et donne les identifiants :

| Organisation | Utilisateur | Mot de passe |
|---|---|---|
| `boutique-demo` | `admin` (gérant) ou `awa` (vendeuse) | `Demo-Comptoir-2026` |

Pour arrêter, fermez la fenêtre noire. La boutique repart à neuf à chaque lancement : ne vous en servez pas pour une vraie boutique.

### Windows

Ouvrez le fichier. Il s'installe dans votre dossier personnel, sans droits d'administrateur, et pose une icône sur le bureau.

La démonstration n'est pas signée par un éditeur reconnu, donc Windows peut afficher « Windows a protégé votre ordinateur ». Touchez **Informations complémentaires**, puis **Exécuter quand même**. Vous pouvez d'abord comparer l'empreinte du fichier avec [SHA256SUMS.txt](https://github.com/Tomota113/comptoir-demo/releases/latest/download/SHA256SUMS.txt).

### Mac

macOS bloque les programmes non signés téléchargés avec un navigateur. Le plus simple est de passer par l'application Terminal.

Puce Apple :

```bash
curl -L https://github.com/Tomota113/comptoir-demo/releases/latest/download/Comptoir-Demo-Mac-Apple-Silicon.tar.gz | tar xz && ./Comptoir-Demo/Comptoir-Demo.command
```

Processeur Intel :

```bash
curl -L https://github.com/Tomota113/comptoir-demo/releases/latest/download/Comptoir-Demo-Mac-Intel.tar.gz | tar xz && ./Comptoir-Demo/Comptoir-Demo.command
```

Si vous avez déjà téléchargé et ouvert l'archive avec un navigateur, tapez `xattr -dr com.apple.quarantine Comptoir-Demo` dans son dossier, puis ouvrez `Comptoir-Demo.command`.

### Linux

```bash
curl -L https://github.com/Tomota113/comptoir-demo/releases/latest/download/Comptoir-Demo-Linux.tar.gz | tar xz && ./Comptoir-Demo/Comptoir-Demo.sh
```

Lancez-la avec un compte ordinaire, pas avec `root`.

## Une visite en cinq minutes

1. **Vendre.** Tapez « cimant », avec la faute : le ciment sort quand même. Mettez 25 sacs, le prix de gros s'applique seul.
2. **Discuter le prix.** Touchez le prix d'une ligne et tapez celui du client. L'ancien reste barré.
3. **Demander l'accord.** Connectez-vous avec `awa` et baissez un prix de 8 %. La vendeuse n'en a pas le droit : le gérant donne son accord sur le même poste.
4. **Vendre à crédit.** Avec `admin`, choisissez « À crédit » et un client. Le bon à signer sort avec ce qui reste à payer.
5. **Dettes.** Ouvrez le client, touchez « Il paie », tapez 20 000. Le reste baisse.
6. **Argent.** Toutes les ventes du jour, l'argent reçu et ce qui est parti à crédit.

## Les écrans

**Vendre** : le panier, le prix de gros et le prix discuté.
![Écran Vendre avec un panier de deux articles](captures/vendre.png)

**Le reçu**, au nom de la boutique, avec la somme en toutes lettres.
![Reçu de vente](captures/recu.png)

**Dettes** : ce qu'un client doit, vente par vente.
![Fiche d'un client qui doit de l'argent](captures/dettes.png)

**Argent** : la journée d'un coup d'œil.
![Liste des ventes du jour avec les totaux](captures/argent.png)

**Articles** : ce qui reste et le prix.
![Liste des articles](captures/articles.png)

**Sur un téléphone**
![Écrans Dettes et Articles sur un téléphone](captures/telephone.png)

## Ce que fait Comptoir

- Vente au détail, en gros, au carton, à la palette ou au mètre, en francs CFA.
- Prix discuté au comptoir, avec un prix minimum et une limite de baisse pour chaque fonction.
- Crédit : bon à signer, paiements en plusieurs fois, reste dû.
- Stock par emplacement, arrivages, articles à racheter, retours de marchandise.
- Reçus, factures, devis et bons imprimables.
- Un compte par employé, avec ses propres droits.

## Comment c'est fait

Serveur en Python (FastAPI), base PostgreSQL, écrans en React. Les montants sont calculés en décimal exact, jamais en virgule flottante. Chaque fichier proposé ici est construit puis lancé automatiquement sur le système auquel il est destiné avant d'être publié.

## Le code source

Le code source n'est pas public : ce dépôt présente le projet et distribue la démonstration. Une question, une panne ou une idée ? Ouvrez une [discussion dans les *Issues*](https://github.com/Tomota113/comptoir-demo/issues).

## Droits

© 2026 Ibrahim Tomota. Tous droits réservés. Vous pouvez télécharger et essayer la démonstration gratuitement ; voir [LICENCE.txt](LICENCE.txt). Les logiciels libres qu'elle contient gardent leur propre licence.
