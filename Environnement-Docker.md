## Création d'image Docker

Si vous voulez créer une image de l'application sur Docker en local, utiliser la commande: 

```
docker build -t [nom de l'image] .
```

## Déploiement sur Dockerhub

Pour déployer l'image sur Docker hub: 

```
docker push [username de docker]/[nom de l'image]:[version]
```