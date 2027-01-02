# Évaluation AWS — Déploiement de modèles par le pipeline

## Étape 1 — Repartir de zéro

Dans AWS Academy, en région `us-east-1`, CloudShell a confirmé que la pile `llm-lab` était absente. Les commandes de lecture n’ont trouvé aucun dépôt ECR, aucune instance de l’exercice encore active, aucun registre S3 de modèles et aucun groupe `launch-wizard-*`.

La formation est conservée dans le dépôt [llm-lab-ancien](https://github.com/tahamesselmani50/llm-lab-ancien). Le dépôt de l’évaluation a été créé depuis le modèle de l’enseignant.

## Étape 2 — Infrastructure CloudFormation

Le dépôt d’images privé `llm-app` a été créé dans ECR. La pile `llm-lab`, déployée avec `infra/stack.yaml`, a atteint `CREATE_COMPLETE`. Les sorties `InstanceId` et `Url` ont été vérifiées. L’instance a également été signalée `Online` par Systems Manager.

Le démarrage automatique a terminé le téléchargement de `llama3.2:3b`. Sur l’URL publique, `/api/health` a confirmé la version `dev` et le modèle prêt. La question « Explique le cloud en une seule phrase courte » a reçu une réponse en français via l’API authentifiée sur EC2, avec HTTP 200 en 39,9 s. Les captures de l’inventaire, des sorties CloudFormation et de la réponse API sont conservées dans le dossier d’évaluation sur le Bureau.

La réponse dans l’interface a également été vérifiée dans Microsoft Edge après un délai d’attente dépassé dans Brave. Voir la [capture de l’interface en fonctionnement](preuves/interface-modele-base.jpg).

### Lecture du modèle

Le paramètre `InstanceType` sélectionne `t3.large`. `WebSecurityGroup` ouvre le port HTTP 80, `BlockDeviceMappings` définit le volume gp3 de 30 Gio et `IamInstanceProfile` réutilise `LabInstanceProfile`. `UserData` contient l’installation automatique. La boucle `until` attend qu’Ollama accepte une commande avant de lui demander de télécharger le modèle.

### Questions de synthèse

1. Le Learner Lab fournit déjà le profil `LabInstanceProfile` et restreint la création de rôles IAM. L’instance utilise les autorisations de ce profil.
2. `NoEcho` masque le paramètre dans les écrans et réponses CloudFormation qui présentent sa valeur. L’application reçoit tout de même le code dans `/opt/llm/.env` sur EC2. Un administrateur de l’instance peut le lire.
3. Le modèle versionné rend les réglages révisables et reproductibles. CloudFormation suit les ressources de la pile et coordonne leur création, leur mise à jour et leur suppression.

## Étape 3 — Pipeline CI/CD

Le workflow fourni par le dépôt neuf était déjà présent à l’emplacement `.github/workflows/ci-cd.yml` et identique à `pipeline/ci-cd.yml`. Le runner Linux x64 `llm-lab-evaluation` a été enregistré après vérification SHA-256 de son archive et démarré comme service sous `ec2-user`.

| Contrôle | Résultat vérifié | Exécution GitHub |
| --- | --- | --- |
| Déploiement initial | Les deux jobs réussissent. L’API publique sert `97ed925`. | [Exécution initiale](https://github.com/tahamesselmani50/llm-lab/actions/runs/53319233907/attempts/1) |
| Personnalisation du titre | Les deux jobs réussissent. Le commit `325b110` affiche « LLM Lab 5DS Taha ». | [Livraison du titre](https://github.com/tahamesselmani50/llm-lab/actions/runs/53320570805) |
| Test négatif | Le commit `f378c25` fait échouer `test_message_trop_long`. `deploy` est ignoré et l’API sert toujours `325b110`. | [Test en échec](https://github.com/tahamesselmani50/llm-lab/actions/runs/53320700202) |
| Correction | Le commit `f88e47c` rétablit la limite de 4 000 caractères et est déployé. | [Correction](https://github.com/tahamesselmani50/llm-lab/actions/runs/53320756295/attempts/1) |
| Retour arrière | La relance réussit. L’API sert `97ed925` et le titre retrouve sa valeur initiale. | [Retour à la version initiale](https://github.com/tahamesselmani50/llm-lab/actions/runs/53319233907/attempts/2) |
| Restauration | La relance réussit. L’API sert `f88e47c` et le prénom est de nouveau dans le titre. | [Version corrigée restaurée](https://github.com/tahamesselmani50/llm-lab/actions/runs/53320756295/attempts/2) |

### Questions de synthèse

1. Le job `test` assure l’intégration continue en contrôlant le code à chaque changement. Le job `deploy` assure le déploiement continu en publiant et faisant tourner l’image correspondant au commit validé.
2. Les identifiants Academy expirent. Le runner tourne sur l’instance et peut utiliser le rôle AWS fourni pour ECR. GitHub n’a pas besoin de stocker de clés AWS pour ce pipeline.
3. Sans le contrôle de santé, le redémarrage du conteneur pourrait être enregistré comme un succès alors que l’API est inaccessible ou sert une ancienne version. Le contrôle vérifie que le SHA attendu répond réellement.

## Étape 4 — Modèle affiné

Avant l’import, la question sur l’adresse de l’École Polytechnique de Sousse a reçu « La Cornue, 4000, Sousse, Tunisie » en 31,6 s. Cette adresse diffère de l’adresse de référence de la fiche. [Réponse du modèle de base dans Edge](preuves/interface-modele-base.jpg).
