# idp-tp-backstage — kit des TP 2 et 3

Kit des travaux pratiques du cours **« Internal Developer Platforms — de l'usine de déploiement au golden path »** (projet FYC ESGI 2026-2027 : Pierre KROB, Aurélien BIZIEN, Patrick LLENSA).

Il contient une application [Backstage](https://backstage.io) générée avec `@backstage/create-app` (Backstage 1.58), prête à être lancée avec sa base PostgreSQL. Seuls Git et Docker sont nécessaires : aucune installation de Node.js ni de Yarn.

## Lancer Backstage

```bash
git clone https://github.com/PierreKROB/idp-tp-backstage.git
cd idp-tp-backstage
docker compose up --build
```

La première construction prend plusieurs minutes. Ouvrez ensuite `http://localhost:7007` et entrez en tant qu'invité (**Guest**).

## Contenu

| Fichier ou dossier | Rôle |
| --- | --- |
| `docker-compose.yml` | Les conteneurs `backstage` et `postgres` |
| `Dockerfile` | Construction de l'image de Backstage, en plusieurs étapes |
| `app-config.yaml` | Configuration de Backstage, modifiée pendant les TP |
| `catalog/` | Fichiers d'entités du catalogue (TP 2) |
| `templates/` | Templates du Scaffolder (TP 3) |
| `.env.example` | Modèle du fichier `.env`, qui contiendra le token GitHub |
| `packages/` | Code de l'application Backstage générée (aucune modification nécessaire) |

`app-config.yaml`, `examples/`, `catalog/` et `templates/` sont montés dans le conteneur. Après une modification :

```bash
docker compose restart backstage   # fichiers de configuration ou d'entités
docker compose up -d               # après une modification de .env
```

## Branches

| Branche | Contenu |
| --- | --- |
| `main` | Point de départ du TP 2 |
| `corrige-tp2` | Corrigé du TP 2 : organisation, système, intégration GitHub |
| `corrige-tp3` | Corrigé du TP 3 : le golden path « Créer un service Node.js » |

## Commandes utiles

```bash
docker compose logs -f backstage           # suivre le journal de Backstage
docker compose ps                          # état des conteneurs
docker compose exec postgres psql -U backstage -l   # bases de données
docker compose down                        # arrêter
docker compose down -v                     # arrêter et effacer la base
```

## Sécurité

- Le token GitHub ne va que dans `.env`, ignoré par Git. Ne le commitez jamais.
- La connexion en invité (`dangerouslyAllowOutsideDevelopment`) n'est acceptable que pour un environnement de TP local. Ne l'exposez pas sur un réseau.
