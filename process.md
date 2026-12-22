# Process de traitement d'une nouvelle demande SaaS – IT Operations

> **En bref** — Ce process décrit le parcours complet d'une nouvelle demande, de sa réception jusqu'à l'ouverture du service à l'ensemble des utilisateurs. Il précise pour chaque étape **qui intervient**, **ce qui est attendu en entrée**, **ce qui est produit** et **quand passer à l'étape suivante**.

![Schéma du process de traitement d'une nouvelle demande SaaS](process-schema.png)

| Information | Valeur |
|---|---|
| **Périmètre** | Nouvelles demandes de mise en place d'un service SaaS |
| **Pilote du process** | CDP ITO (chef de projet IT Operations) |
| **Version** | 1.0 |
| **Dernière mise à jour** | Décembre 2026 |

---

## Sommaire

1. [Vue d'ensemble](#vue-densemble)
2. [Acteurs et responsabilités](#acteurs-et-responsabilites)
3. [Détail des étapes](#detail-des-etapes)
4. [Check-lists](#check-lists)
5. [Glossaire](#glossaire)

---

## Vue d'ensemble

| Phase | Étapes | Objectif | Livrable de fin de phase |
|---|---|---|---|
| **01 · Initialisation** | 1 → 2 | Qualifier la demande et ouvrir le dossier | DAS créé avec son code ITLiveMaps |
| **02 · Cadrage architecture** | 3 → 5 | Valider la solution technique cible | DAT à jour |
| **03 · Préparation réalisation** | 6 → 8 | Mobiliser l'équipe de réalisation et lui transmettre un dossier complet | Pack de transmission remis à l'équipe Système |
| **04 · Configuration & recette** | 9 → 11 | Configurer le service et le valider avec un groupe de test | Validation du test (GO / NO GO) |
| **05 · Mise en service** | 12 → 13 | Passer en production et ouvrir le service à tous | Change réalisé, service ouvert à tous les utilisateurs |

**Enchaînement :**
`Nouvelle demande` → `DAS + code ITLiveMaps` → `Ressource Archi (David)` → `Point architecture ITO` → `Mise à jour du DAT` → `Ressource Réalisation (Norman)` → `CDP ITO identifié` → `Transmission à l'équipe Système` → `Configuration` → `Live test` → **Test validé ?** → `Demande de change` → `Mise en service & ouverture globale`

---

## Acteurs et responsabilités

| Acteur | Rôle dans le process |
|---|---|
| **Demandeur** (métier / entité) | Exprime le besoin, fournit les informations fonctionnelles et désigne les utilisateurs de test |
| **CDP ITO** | Pilote la demande de bout en bout : DAS, sollicitation des ressources, transmission, organisation du test, demande de change |
| **Architecture ITO** (ressource via David) | Analyse la cible technique, anime le point d'architecture, met à jour le DAT |
| **Réalisation** (ressource via Norman · équipe Système) | Configure le service, participe au live test, réalise la mise en service |
| **Utilisateurs de test** (côté SaaS) | Testent le service en conditions réelles lors de l'atelier et confirment son bon fonctionnement |

### Matrice RACI

*R = Réalise · A = Approuve / responsable final · C = Consulté · I = Informé*

| Étape | Demandeur | CDP ITO | Architecture ITO | Réalisation / Système | Utilisateurs test |
|---|:-:|:-:|:-:|:-:|:-:|
| 1. Nouvelle demande | **R** | A | I | – | – |
| 2. Création du DAS + code ITLiveMaps | C | **R/A** | I | – | – |
| 3. Demande de ressource Archi | – | **R/A** | I | – | – |
| 4. Point architecture ITO | C | C | **R/A** | I | – |
| 5. Mise à jour du DAT | – | C | **R/A** | I | – |
| 6. Demande de ressource Réalisation | C | **R/A** | – | I | – |
| 7. CDP ITO identifié | I | **R/A** | – | I | – |
| 8. Transmission à l'équipe Système | – | **R/A** | C | I | – |
| 9. Configuration | – | C | C | **R/A** | – |
| 10. Live test | C | **A** | – | **R** | **R** |
| 11. Validation du test | C | **A** | – | C | **R** |
| 12. Demande de change | I | **R/A** | – | C | – |
| 13. Mise en service & ouverture globale | I | **A** | – | **R** | I |

> ℹ️ Cette matrice est proposée à partir des rôles décrits dans le process : à valider avec l'équipe avant publication.

---

## Détail des étapes

### Phase 01 · Initialisation

#### Étape 1 — Nouvelle demande

| | |
|---|---|
| **Responsable** | Demandeur → CDP ITO |
| **Objectif** | Recevoir la demande et vérifier qu'elle contient les informations nécessaires pour être traitée |
| **Entrées** | Expression du besoin (service SaaS concerné, objectif, périmètre, échéance souhaitée) |
| **Livrable** | Demande qualifiée |

**Actions**
- Enregistrer la demande et en accuser réception.
- Vérifier que le besoin, le service SaaS concerné et le périmètre (entités, nombre d'utilisateurs) sont clairs.
- Compléter les informations manquantes avec le demandeur.

**✅ Critère de passage :** le besoin est compris et le périmètre est connu.

---

#### Étape 2 — Création du DAS avec le code ITLiveMaps

| | |
|---|---|
| **Responsable** | CDP ITO |
| **Objectif** | Ouvrir le dossier de référence de la demande et le rattacher au référentiel applicatif |
| **Entrées** | Demande qualifiée |
| **Livrable** | **DAS** créé et référencé avec son **code ITLiveMaps** |

**Actions**
- Créer le DAS de la demande.
- Récupérer ou créer le code applicatif dans **ITLiveMaps** et le reporter dans le DAS.
- Conserver le lien du DAS : il sera transmis à toutes les équipes.

**✅ Critère de passage :** le DAS existe et porte le code ITLiveMaps.

---

### Phase 02 · Cadrage architecture

#### Étape 3 — Demande de ressource Architecture

| | |
|---|---|
| **Responsable** | CDP ITO |
| **Contact** | **David** — affectation d'une ressource d'architecture |
| **Objectif** | Obtenir un architecte pour étudier la demande |
| **Entrées** | Lien du DAS, résumé du besoin |
| **Livrable** | Architecte affecté à la demande |

**Actions**
- Contacter David en lui transmettant le lien du DAS et un résumé du besoin.
- Convenir d'une date pour le point d'architecture.

**✅ Critère de passage :** une ressource d'architecture est affectée et le point d'architecture est planifié.

---

#### Étape 4 — Point avec l'architecture ITO

| | |
|---|---|
| **Responsable** | Architecture ITO (avec le CDP ITO) |
| **Objectif** | Valider la solution cible et identifier les prérequis techniques |
| **Entrées** | DAS, besoin, documentation SaaS si disponible |
| **Livrable** | Décisions d'architecture et prérequis identifiés |

**Points à couvrir**
- Mode d'accès et d'authentification au service SaaS.
- Flux, échanges de données et intégrations nécessaires.
- Exigences de sécurité et de conformité.
- Prérequis techniques côté infrastructure et côté SaaS.

**✅ Critère de passage :** la solution cible est validée et les prérequis sont connus.

---

#### Étape 5 — Mise à jour du DAT

| | |
|---|---|
| **Responsable** | Architecture ITO |
| **Objectif** | Formaliser la solution technique retenue |
| **Entrées** | Conclusions du point d'architecture |
| **Livrable** | **DAT** à jour |

**Actions**
- Mettre à jour le DAT avec la solution retenue, les flux et les prérequis.
- Partager le DAT avec le CDP ITO.

**✅ Critère de passage :** le DAT est à jour et partagé.

---

### Phase 03 · Préparation de la réalisation

#### Étape 6 — Demande de ressource Réalisation

| | |
|---|---|
| **Responsable** | CDP ITO |
| **Contact** | **Norman** — affectation d'une ressource de réalisation |
| **Objectif** | Mobiliser l'équipe qui va configurer le service |
| **Livrable** | Ressource de réalisation affectée |

**Informations à fournir à Norman**
- 🎯 **Le besoin, exprimé clairement** : ce qui doit être mis en place et pour quel usage.
- 👥 **Les utilisateurs souhaités** : qui doit avoir accès au service.
- 🧪 **L'équipe de test** : les utilisateurs qui participeront au test.
- 📄 **La documentation de mise en place côté SaaS**, si elle est disponible.

**✅ Critère de passage :** une ressource de réalisation est affectée.

---

#### Étape 7 — CDP ITO identifié

| | |
|---|---|
| **Responsable** | CDP ITO |
| **Objectif** | Désigner l'interlocuteur unique qui pilote la suite de la demande |
| **Livrable** | CDP ITO référent connu de toutes les parties |

**Actions**
- Confirmer le nom du CDP ITO référent auprès du demandeur, de l'architecture et de l'équipe de réalisation.
- Indiquer le CDP ITO référent dans le DAS.

**✅ Critère de passage :** toutes les parties savent qui contacter.

---

#### Étape 8 — Transmission de la demande à l'équipe de réalisation (équipe Système)

| | |
|---|---|
| **Responsable** | CDP ITO |
| **Destinataire** | Équipe Système (réalisation) |
| **Objectif** | Remettre à l'équipe Système toutes les informations nécessaires pour configurer le service sans aller-retour |
| **Livrable** | **Pack de transmission** complet |

**Contenu obligatoire du pack de transmission**

| Élément | Description |
|---|---|
| 🔗 **Lien du DAS** | Dossier de référence de la demande |
| 📘 **Documentation technique et procédure de mise en place** | DAT, documentation SaaS, procédure de configuration |
| 👥 **Liste des utilisateurs à ajouter** | Utilisateurs cibles de l'ouverture globale |
| 🧪 **Liste de test** | Utilisateurs du groupe de test |

**✅ Critère de passage :** l'équipe Système confirme que le pack est complet et compréhensible.

---

### Phase 04 · Configuration & recette

#### Étape 9 — Configuration

| | |
|---|---|
| **Responsable** | Équipe Système |
| **Objectif** | Paramétrer le service selon le DAT et la procédure SaaS |
| **Entrées** | Pack de transmission |
| **Livrable** | Service configuré, prêt à être testé |

**Actions**
- Réaliser la configuration selon la procédure.
- Informer le CDP ITO de la fin de la configuration.

**✅ Critère de passage :** la configuration est terminée.

---

#### Étape 10 — Mise en place sur un groupe de test (live test)

| | |
|---|---|
| **Responsable** | CDP ITO (organisation) · Équipe Système (réalisation) |
| **Format recommandé** | **Atelier de live test** |
| **Participants** | CDP ITO · Configurateur côté Système · Utilisateurs de test côté SaaS |
| **Objectif** | Activer le service pour le groupe de test et le vérifier en conditions réelles |
| **Livrable** | Résultat du test et éventuelles anomalies |

**Déroulé type de l'atelier**
1. Activation du service pour les utilisateurs de test.
2. Connexion de chaque utilisateur de test.
3. Vérification des fonctionnalités et des accès attendus.
4. Correction en direct si possible, sinon relevé des anomalies.
5. Conclusion : test validé ou non.

**✅ Critère de passage :** le résultat du test est partagé.

---

#### Étape 11 — Point de contrôle : test validé ?

| Résultat | Suite |
|---|---|
| ✅ **OUI** | Passage à l'étape 12 — Demande de change |
| ❌ **NON** | Retour à l'étape 9 — corrections de la configuration, puis nouveau test |

---

### Phase 05 · Mise en service

#### Étape 12 — Demande de change

| | |
|---|---|
| **Responsable** | CDP ITO |
| **Objectif** | Faire autoriser et planifier la mise en service |
| **Entrées** | Test validé, liste des utilisateurs à ajouter |
| **Livrable** | **Change** validé et planifié |

**Actions**
- Créer la demande de change en y joignant le lien du DAS et le résultat du test.
- Planifier la date de mise en service avec l'équipe Système.
- Informer le demandeur de la date prévue.

**✅ Critère de passage :** le change est validé et la date est fixée.

---

#### Étape 13 — Mise en service et ouverture globale

| | |
|---|---|
| **Responsable** | Équipe Système (réalisation) · CDP ITO (pilotage) |
| **Objectif** | Ouvrir le service à l'ensemble des utilisateurs |
| **Livrable** | Service ouvert à toute la liste des utilisateurs |

**Actions**
- Ajouter l'ensemble des utilisateurs de la liste.
- Vérifier l'accès sur un échantillon d'utilisateurs.
- Informer le demandeur et les utilisateurs de l'ouverture.
- Clôturer la demande et mettre à jour le DAS.

**✅ Critère de fin :** tous les utilisateurs de la liste ont accès au service et la demande est clôturée.

---

## Check-lists

### Avant la transmission à l'équipe Système (étape 8)

- [ ] DAS créé avec son code ITLiveMaps
- [ ] DAT à jour
- [ ] Ressource de réalisation affectée (Norman)
- [ ] CDP ITO référent identifié
- [ ] Documentation technique et procédure de mise en place jointes
- [ ] Liste des utilisateurs à ajouter
- [ ] Liste des utilisateurs de test

### Avant l'atelier de live test (étape 10)

- [ ] Configuration terminée
- [ ] Date de l'atelier fixée avec le configurateur Système et les utilisateurs de test
- [ ] Scénarios de test préparés
- [ ] Accès du groupe de test activés

### Avant la mise en service (étape 13)

- [ ] Test validé
- [ ] Change validé et planifié
- [ ] Demandeur et utilisateurs informés de la date
- [ ] Liste définitive des utilisateurs à ajouter

---

## Glossaire

| Terme | Définition |
|---|---|
| **CDP ITO** | Chef de projet IT Operations, pilote de la demande |
| **DAS** | Dossier de référence ouvert pour chaque nouvelle demande |
| **DAT** | Dossier d'architecture technique décrivant la solution retenue |
| **ITLiveMaps** | Référentiel applicatif qui attribue le code de l'application |
| **Change** | Demande de changement à faire valider avant toute mise en production |
| **Live test** | Test en conditions réelles avec un groupe restreint d'utilisateurs, organisé en atelier |
| **Ouverture globale** | Activation du service pour l'ensemble des utilisateurs prévus |
