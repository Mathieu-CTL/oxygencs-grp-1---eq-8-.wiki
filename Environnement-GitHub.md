## Description
Ceci est un guide sur le tableau Kanban et la mise en place du pipeline à l'aide de GitHub Actions

### Tableau Kanban

Nous utilisons le même tableau Kanban que le projet Metrics lors du laboratoire 1

Ce tableau comporte cinq colonnes: 
-  **Backlog** qui contient les tâches à considérer.
-  **À faire** qui contient les tâches à faire.
-  **En cours** qui contient les tâches sur lesquels on travaille présentement. Trois tâches par personne maximum (WIP).
-  **Revue**  qui contient les tâches qui doivent être révisées par un autre membre de l'équipe, sous forme de pull request.
-  **Terminée** qui contient les tâches accomplies qui fait pars du projet. Lorsque le pull-request a été accepté et la tâche est terminée.

Pour les colonnes **Backlog** et **Terminée**, des déclencheurs ont été configuré lors de la création et la fermeture des tâches.