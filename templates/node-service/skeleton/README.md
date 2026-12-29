# ${{ values.name }}

${{ values.description }}

Service créé avec le golden path « Créer un service Node.js », maintenu par l'équipe plateforme.

## Lancer le service en local

```bash
docker build -t ${{ values.name }} .
docker run --rm -p 3000:3000 ${{ values.name }}
```

Puis : `curl http://localhost:3000/health`

## Chaîne d'exécution

À chaque push sur `main`, le workflow `.github/workflows/build.yml` construit l'image
et la publie dans GitHub Container Registry, taguée avec le SHA du commit.
