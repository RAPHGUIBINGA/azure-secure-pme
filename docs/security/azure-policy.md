# Azure Policy — Gouvernance et contrôle des ressources

## 1. Présentation

Dans le cadre du projet **AZURE SECURE PME**, Azure Policy est utilisé pour renforcer la gouvernance et contrôler la configuration des ressources Cloud.

L'objectif est de vérifier que les ressources déployées respectent les règles définies pour l'infrastructure de la PME.

## 2. Stratégie configurée

Une stratégie Azure intégrée a été attribuée au groupe de ressources du projet.

- **Nom :** Audit resource location matches resource group location
- **Nom de l'attribution :** audit-location-rg-azure-secure-pme
- **Version :** 2.1.*
- **Catégorie :** General
- **Type :** Built-in Policy
- **Étendue :** rg-azure-secure-pme
- **Effet :** Audit

## 3. Objectif de sécurité

Cette stratégie contrôle la cohérence géographique entre l'emplacement d'une ressource Azure et celui de son groupe de ressources.

Le groupe de ressources `rg-azure-secure-pme` est configuré dans la région **France Central**.

La stratégie permet donc d'identifier les ressources dont l'emplacement ne correspond pas à celui du groupe de ressources.

Les ressources dont l'emplacement est `global` sont exclues de cette comparaison par la règle intégrée.

## 4. Choix de l'effet Audit

L'effet `Audit` permet de signaler les ressources qui ne respectent pas la règle sans bloquer leur création ou leur modification.

Ce choix est adapté à la phase de conception du projet : il permet de surveiller la conformité tout en conservant la souplesse nécessaire aux déploiements.

Contrairement à l'effet `Deny`, l'effet `Audit` n'empêche pas une opération non conforme.

## 5. Périmètre de l'attribution

L'attribution est appliquée directement au groupe de ressources :

`rg-azure-secure-pme`

Aucune étendue n'est exclue.

Cette configuration évite d'appliquer inutilement cette attribution à l'ensemble de l'abonnement Azure.

## 6. État actuel

La stratégie a été créée et son attribution a été vérifiée dans le portail Azure.

Le groupe de ressources ne contient pas encore de ressources déployées. Il n'est donc pas possible de présenter à ce stade des résultats de conformité réels pour des ressources de ce groupe.

Une nouvelle évaluation pourra être observée après le déploiement des premières ressources.

## 7. Apport pour AZURE SECURE PME

Cette configuration contribue à :

- Renforcer la gouvernance de l'infrastructure Cloud.
- Contrôler la cohérence des régions utilisées.
- Identifier les écarts de configuration.
- Préparer une infrastructure conforme aux bonnes pratiques.
- Éviter les blocages de déploiement pendant la phase de développement.

## 8. Conclusion

L'intégration d'Azure Policy constitue une première étape dans la mise en place d'une gouvernance Cloud sécurisée pour AZURE SECURE PME.

Cette stratégie permet de contrôler les emplacements des ressources sans interrompre les opérations de déploiement. Elle pourra être complétée par d'autres politiques de sécurité et de conformité à mesure que l'infrastructure évoluera.
