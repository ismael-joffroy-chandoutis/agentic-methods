[English](README.md) · **Français**

# Agentic methods

Méthodes réutilisables pour construire des systèmes d'agents IA qui produisent
des livrables lisibles. Aucune donnée client ici : ce sont des méthodes, pas des cas.

## Méthodes

- **[GEO / AEO audit](geo-aeo-audit-method.md)** : mesurer et améliorer la visibilité
  d'une marque dans les réponses des IA (ChatGPT, Gemini, Perplexity, Google AI Overviews).
- **[Reporting agentique](agentic-reporting-method.md)** : structurer un reporting mensuel
  qui se produit seul à partir de documents déposés.
- **[Harness QC multi-agents](multi-agent-qc-harness.md)** : vérifier de façon adversariale
  ce que des agents produisent, avec un contrôleur-rattrapeur après chaque écriture.

## Six leçons d'une nuit de travail agentique

Un service documentaire conduit par des agents, mené en une nuit du prototype au
déploiement répété : un contrôle en liste fermée des sources qu'un rapport cite, une
boucle de correction par mail testée en conditions réelles, un déploiement serveur
répété en conteneur avant d'acheter la machine, la même tâche exécutée sur quatre
moteurs de raisonnement, et une mesure rétrospective du coût complet du dossier. Tout
est anonymisé : ce qui se généralise est la méthode, jamais le cas.

1. **[Barrière d'ancrage des sources](lessons/01-source-anchoring.md)** : un rapport
   généré citait une source jamais déposée, et la barrière de sortie ne l'a pas vue.
   Le contrôle en liste fermée qui ferme la porte.
2. **[Boucle de correction transparente](lessons/02-transparent-correction-loop.md)** :
   annoncer une correction n'est pas la prouver. Diff de blocs entre passes, refus de
   livrer quand la zone visée n'a pas bougé, et réponse honnête au cas « déjà
   satisfait ».
3. **[Le mail comme seule interface](lessons/03-email-as-only-interface.md)** : pas de
   portail, pas d'application. Machine à états, SQLite comme registre, plafond de
   passes, et le garde-fou destinataires qui répond à l'expéditeur réel plutôt qu'à
   une configuration.
4. **[Répéter le déploiement en conteneur](lessons/04-rehearse-deployment-in-container.md)** :
   systemd réellement en PID 1, huit écarts bloquants trouvés avant de dépenser un
   euro d'hébergement, et un verrou qui promettait plus qu'il ne tenait.
5. **[Agnosticisme moteur](lessons/05-engine-agnosticism.md)** : la même tâche sur
   quatre moteurs de quatre familles, dont un modèle local à poids ouverts. Ce que ça
   prouve, ce que ça ne prouve pas, et pourquoi la production appelle l'API HTTP et
   non le CLI agentique (facteur d'environ 300 sur le coût).
6. **[Coût rétrospectif d'un dossier d'agents](lessons/06-retrospective-cost.md)** :
   mesurer séparément le temps machine et le temps humain. Un temps machine supérieur
   d'un ordre de grandeur au temps de présence, la moitié de la facture en relecture de
   contexte plutôt qu'en production de texte, et le poids des fichiers qui ne dit
   absolument rien du coût.

## Code générique

Quatre contrôles réutilisables et déterministes dans [`code/`](code/) : barrière de
sortie, ancrage des sources, diff de blocs, ancrage numérique.
Aucun n'appelle de modèle : même entrée, même verdict, toujours.

## Licence

Textes : CC BY-SA 4.0 ([LICENSE](LICENSE)). Code : MIT ([LICENSE-CODE](LICENSE-CODE)).
Par Ismaël Joffroy Chandoutis.
