## Description
Ceci est un guide sur le fonctionnement du tableau Kanban et la mise en place du pipeline à l'aide de GitHub Actions.

## Tableau Kanban

Nous utilisons le même tableau Kanban que le projet Metrics lors du laboratoire 1

Ce tableau comporte cinq colonnes: 
-  **Backlog** qui contient les tâches à considérer.
-  **À faire** qui contient les tâches à faire.
-  **En cours** qui contient les tâches sur lesquels on travaille présentement. Trois tâches par personne maximum (WIP).
-  **Revue**  qui contient les tâches qui doivent être révisées par un autre membre de l'équipe, sous forme de pull request.
-  **Terminée** qui contient les tâches accomplies qui fait pars du projet. Lorsque le pull-request a été accepté et la tâche est terminée.

Pour les colonnes **Backlog** et **Terminée**, des déclencheurs ont été configuré lors de la création et la fermeture des tâches.

## Modèles et étiquettes

Nous utilisons les mêmes [modèles](https://github.com/Mathieu-CTL/metrics-e24-grp1-eq8/wiki/Environnement-GitHub#création-des-modèles-personnalisés) et [étiquettes](https://github.com/Mathieu-CTL/metrics-e24-grp1-eq8/wiki/Environnement-GitHub#création-des-étiquettes) trouvés dans le projet sur les métriques.

## Pipeline CI avec GitHub Actions

Un pipeline d'intégration continue est mis en place pour s'assurer que chaque nouvelle version de l'application est fonctionnelle. À chaque fois qu'un changement est fait dans le _main_ (commit et push), le pipeline est déclenché. Notre pipeline accompli trois tâches:
-  **tests** qui lance les tests d'intégration de l'application. Si les tests échouent, les tâches qui suivront ne seront pas exécutées. 
-  **linting et formatting** qui s'assure que la qualité de code de l'application est correct.
-  **build et deploy** qui lance la création et le déploiement des images docker de l'application avec un tag latest et un autre avec un tag unique. Pour ce dernier, nous avons choisi de mettre le `github.run_id` car il sera toujours unique. Cette dernière étape ne sera pas lancer si les tests ne passent pas.

### Les étapes du pipeline
Le pipeline de Oxygencs suit les mêmes étapes de celui des métriques, voir [ici](https://github.com/Mathieu-CTL/metrics-e24-grp1-eq8/wiki/Environnement-GitHub#%C3%A9tapes-de-notre-pipeline)
## Politique des branches
Le style [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) est utilisé pour nos branches.