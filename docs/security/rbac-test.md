# Vérification de la configuration Azure RBAC

## 1. Objectif

Vérifier que le compte Auditeur AZURE SECURE PME dispose uniquement d'un accès en lecture au groupe de ressources `rg-azure-secure-pme`.

Cette configuration applique le principe du moindre privilège.

## 2. Compte utilisé

- Nom : Auditeur AZURE SECURE PME
- Identifiant : `auditeur01@raphguibinga9gmail.onmicrosoft.com`
- Type : Utilisateur Microsoft Entra ID
- Rôle Azure : Reader (Lecteur)

## 3. Portée de l'attribution

- Ressource : `rg-azure-secure-pme`
- Portée : Cette ressource
- Rôle attribué : Lecteur (Reader)

Le compte principal conserve le rôle Owner (Propriétaire) hérité de l'abonnement.

## 4. Résultats des vérifications

Les vérifications suivantes ont été réalisées dans le portail Azure :

| Vérification | Résultat |
|---|---|
| Connexion au portail Azure | Réussie |
| Visibilité du groupe de ressources | Confirmée |
| Accès au menu Contrôle d'accès (IAM) | Confirmé |
| Attribution du rôle Reader | Confirmée |
| Vérification de l'accès effectif | 1 attribution Reader |
| Affectations de refus | 0 |

Azure confirme que le rôle Lecteur permet d'afficher les ressources sans autoriser leur modification.

## 5. Analyse de sécurité

La séparation des responsabilités permet de limiter les privilèges :

- Le propriétaire conserve les droits d'administration.
- L'auditeur dispose d'un accès en lecture au groupe de ressources.
- L'auditeur ne reçoit pas de rôle Contributor ou Owner sur cette ressource.

Le principe du moindre privilège réduit les risques liés à l'attribution excessive de permissions.

## 6. Limites du test

Le test confirme l'attribution et la portée du rôle Reader dans Azure.

Une tentative de modification ou d'attribution de rôle n'a pas été menée jusqu'à un refus explicite d'autorisation. Ces restrictions sont donc déduites des permissions du rôle Reader et ne sont pas présentées comme des refus effectivement observés.

Le groupe de ressources ne contient actuellement aucune ressource déployée.

## 7. Conclusion

La configuration Azure RBAC du projet AZURE SECURE PME est mise en place et vérifiée dans le portail Azure.

Le compte Auditeur possède le rôle Reader sur le groupe de ressources `rg-azure-secure-pme`, tandis que le compte principal conserve le rôle Owner hérité de l'abonnement.

Cette configuration constitue une première mise en œuvre du principe du moindre privilège.
