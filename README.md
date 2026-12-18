# router-data-jobs

Tâches de données planifiées de RouteR (GPS poids lourds) : ingestion DiaLog, restrictions
officielles, import OpenStreetMap et keep-alive des bases Supabase.

Ce dépôt ne contient que des workflows GitHub Actions. Le code des tâches reste dans le dépôt
privé de l'app : chaque job le récupère avec un jeton en lecture seule, puis le lance. Les
secrets ne sont lisibles que par les workflows de ce dépôt, qui ne tournent que sur planning ou
lancement manuel, jamais sur une pull request.
