# Contribuer

La contribution externe n’est pas encore ouverte. Ce document fixe les règles qui s’appliqueront lorsqu’un dépôt vitrine sera effectivement ouvert aux contributions.

## Avant de commencer

- Vérifiez que le dépôt concerne bien un contenu public générique : aucun code client, aucune donnée réelle, aucun secret.
- Pour une modification importante, ouvrez d’abord une issue courte décrivant l’intention. Évitez les propositions de catalogue commercial : ce GitHub sert de vitrine technique et pédagogique.
- Les commentaires et les messages des commits sont en français ; les identifiants du code restent en anglais.

## Proposer une modification

1. Créez une branche dédiée, avec un nom court et explicite.
2. Faites une modification minimale et lisible, sans changement de périmètre implicite.
3. Si le dépôt comporte des tests, du lint ou un typecheck, exécutez les commandes du projet et indiquez dans la pull request celles qui ont réellement été lancées.
4. Décrivez dans la pull request : ce qui change, pourquoi, et ce qui a été vérifié. Une seule idée par pull request.

## Règles

- N’ajoutez ni secret, ni jeton, ni mot de passe, ni fichier `.env`, ni configuration d’infrastructure interne.
- N’ajoutez ni nom de client, ni document métier réel, ni donnée personnelle, ni lien vers un espace de travail interne.
- N’introduisez pas de dépendance payante et n’appelez pas de service externe non approuvé par BCS Formation.
- Ne réutilisez pas l’ancienne identité hors charte et ne modifiez pas l’identité BCS Formation sans accord du fondateur.
- Respectez la licence du dépôt. Tant qu’aucune licence n’est publiée, aucun code n’est réutilisable : demandez l’autorisation.

## Signalement

Une vulnérabilité se signale selon la procédure décrite dans `SECURITY.md`, pas dans une pull request publique.
