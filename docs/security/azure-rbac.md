# Gestion des accès Azure RBAC

## 1. Présentation

Dans le cadre du projet AZURE SECURE PME, Azure Role-Based Access Control (RBAC) est utilisé pour gérer les autorisations des utilisateurs sur les ressources Azure.

L'objectif est d'appliquer le principe du moindre privilège : chaque utilisateur dispose uniquement des permissions nécessaires à ses missions.

## 2. Objectif de la configuration

La configuration mise en place consiste à séparer les responsabilités entre deux profils :

- Administrateur : gestion complète des ressources et des accès.
- Auditeur : consultation des ressources sans possibilité de modification.

Cette séparation permet de limiter les risques liés aux accès excessifs.

## 3. Environnement utilisé

| Élément | Configuration |
|---|---|
| Plateforme | Microsoft Azure |
| Annuaire | Microsoft Entra ID |
| Abonnement | Azure subscription |
| Groupe de ressources | rg-azure-secure-pme |
| Région | France Central |
| Service de contrôle d'accès | Azure RBAC |

## 4. Rôles configurés

### 4.1 Administrateur — Owner

- Identité : guisb's demeraude
- Rôle : Propriétaire (Owner)
- Portée : Abonnement (hérité)

Le rôle Owner permet de gérer les ressources et les autorisations. Cette attribution est héritée de l'abonnement et n'a pas été modifiée.

### 4.2 Auditeur — Reader

- Nom d'affichage : Auditeur AZURE SECURE PME
- Identifiant : auditeur01@raphguibinga9gmail.onmicrosoft.com
- Type d'utilisateur : Membre
- Poste : Auditeur cybersécurité
- Rôle : Lecteur (Reader)
- Portée : rg-azure-secure-pme

Le rôle Reader permet de consulter les ressources Azure dans le périmètre attribué, sans autoriser leur modification ni la gestion des attributions de rôles.

## 5. Principe du moindre privilège

La séparation des rôles permet de distinguer les responsabilités :

| Profil | Rôle Azure | Autorisations principales |
|---|---|---|
| Administrateur | Owner | Gestion des ressources et des accès |
| Auditeur | Reader | Consultation des ressources |

L'auditeur ne reçoit pas de privilèges administratifs. Son accès est limité au groupe de ressources du projet.

## 6. Portée de l'attribution

Le rôle Reader a été attribué au niveau du groupe de ressources :

`rg-azure-secure-pme`

Cette portée évite d'accorder inutilement des permissions à l'échelle de tout l'abonnement.

## 7. Vérification

Après l'attribution, la page Contrôle d'accès (IAM) du groupe de ressources affiche deux attributions :

| Utilisateur | Rôle | Portée |
|---|---|---|
| guisb's demeraude | Owner | Abonnement (hérité) |
| Auditeur AZURE SECURE PME | Reader | Cette ressource |

La présence de ces deux attributions confirme que la configuration RBAC a été enregistrée dans Azure.

## 8. Apports en matière de sécurité

Cette configuration permet :

- De séparer les responsabilités administratives et d'audit.
- De limiter les privilèges accordés aux utilisateurs.
- De réduire les risques de modification non autorisée.
- De restreindre les accès au périmètre nécessaire.
- De faciliter la gouvernance des identités et des ressources.

## 9. État actuel et limites

La configuration des rôles Owner et Reader est réalisée et vérifiée dans le portail Azure.

Le compte auditeur a été créé dans Microsoft Entra ID et son attribution Reader est visible dans Azure RBAC.

La connexion effective avec ce compte et les tests pratiques de ses permissions restent à réaliser. La démonstration complète de ses capacités de lecture seule devra donc être effectuée lors d'une prochaine étape.

## 10. Conclusion

La mise en place d'Azure RBAC dans AZURE SECURE PME constitue une première mesure concrète de sécurisation des accès.

La séparation entre administrateur et auditeur applique le principe du moindre privilège et prépare une gestion des autorisations adaptée aux besoins d'une PME.

**AZURE SECURE PME — Concevoir, sécuriser et maîtriser son infrastructure Cloud.**
