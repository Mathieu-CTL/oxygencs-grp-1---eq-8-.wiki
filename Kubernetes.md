## Description

Voir [Wiki Metrics](https://github.com/Mathieu-CTL/metrics-e24-grp1-eq8/wiki/Kubernetes#description)

## Fichiers de configuration
### deployment.yaml
Ce fichier définit un déploiement Kubernetes nommé oxygencs-deployment dans le namespace grp01eq8-namespace. Il configure un conteneur basé sur notre image log680equipe8/oxygencs:latest, en utilisant des ConfigMaps et Secrets pour gérer les variables d'environnement sensibles et non sensibles. Le déploiement spécifie la mémoire allouées pour le conteneur.

### pod.yaml

Même fonction que celui de [pod.yaml Metrics](https://github.com/Mathieu-CTL/metrics-e24-grp1-eq8/wiki/Kubernetes#podyaml) mais juste que le pod est nommé *oxygencs-pod* et l'image est *log680equipe8/oxygencs:latest*