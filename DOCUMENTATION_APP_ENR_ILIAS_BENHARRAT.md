# Documentation Complète - Application ENR

## Table des Matières

### 📘 Pour Tous
1. [Introduction Grand Public](#introduction-grand-public)
2. [Comprendre l'Application Sans Être Développeur](#comprendre-lapplication-sans-être-développeur)
3. [Les Grandes Fonctionnalités Expliquées Simplement](#les-grandes-fonctionnalités-expliquées-simplement)

### 🔧 Pour les Développeurs
4. [Vue d'Ensemble Technique](#vue-densemble-technique)
5. [Architecture Technique](#architecture-technique)
6. [Technologies Utilisées](#technologies-utilisées)
7. [Structure du Projet](#structure-du-projet)
8. [Backend - Architecture et Services](#backend---architecture-et-services)
9. [Frontend - Interface et Composants](#frontend---interface-et-composants)
10. [Intégrations Tierces](#intégrations-tierces)
11. [Flux Métier Principaux](#flux-métier-principaux)
12. [Problèmes et Contraintes Techniques](#problèmes-et-contraintes-techniques)
13. [Guide de Déploiement](#guide-de-déploiement)

---

# 📘 PARTIE GRAND PUBLIC (Non-Technique)

## Introduction Grand Public

### Qu'est-ce que cette application ?

Imaginez une entreprise qui vend et installe des **panneaux solaires**. Cette entreprise a besoin d'un outil pour gérer tout son travail : depuis le premier contact avec un client potentiel jusqu'à la signature du contrat et l'installation des panneaux.

 l'application aide les commerciaux et l'entreprise à :
- 📱 Ne jamais oublier un rendez-vous
- 📋 Garder toutes les informations clients au même endroit
- 💰 Calculer automatiquement les prix et les aides de l'État
- ✍️ Faire signer les contrats directement sur tablette, téléphone ou ordinateur

### À qui sert cette application ?

👔 **Les Commerciaux** : Pour gérer leurs clients et rendez-vous
👨‍💼 **Les Managers** : Pour suivre les performances de l'équipe
👷 **Les Installateurs** : Pour voir les chantiers à venir
👩‍💼 **L'Administration** : Pour gérer les documents et contrats

---

## Les Grandes Fonctionnalités Expliquées Simplement

### 1. 📅 Gestion des Rendez-vous

**Ce que ça fait :**

- Rappelle les rendez-vous du jour
- Montre où se rendre (avec une carte google maps)
- Garde l'historique de toutes les visites

**Exemple concret :**
Marc, commercial, ouvre l'app le matin et voit :
- "3 rendez-vous aujourd'hui"
- "Premier RDV : 9h - M. Dupont - 12 rue de la Paix"
- Avec un bouton pour lancer le GPS

### 2. 👥 Gestion des Clients (Prospects)

**Ce que ça fait :**

- Toutes les infos clients (nom, adresse, téléphone)
- L'historique des échanges
- Les documents liés

**Exemple concret :**
Marie cherche "Dupont" et trouve instantanément :
- Les 3 clients Dupont
- Leurs derniers devis
- Les notes des précédents rendez-vous

### 3. 💰 Création de Devis et Bons de Commande

**Ce que ça fait :**

- Calcule automatiquement les prix
- Ajoute les aides de l'État (MaPrimeRénov', etc.)
- Génère un beau document PDF

**Exemple concret :**
1. Le commercial sélectionne : "10 panneaux solaires"
2. L'app calcule automatiquement :
   - Prix matériel : 15 000€
   - TVA réduite : 1 500€
   - Aide de l'État : -3 000€
   - **Total à payer : 13 500€**
3. Un PDF est créé en 2-10 secondes

### 4. ✍️ Signature Électronique

**Ce que ça fait :**

- Le client signe sur la tablette
- C'est légal et sécurisé
- Le document signé est envoyé par email

**Exemple concret :**
1. Le commercial montre le contrat sur sa tablette
2. M. Dupont lit et signe avec son doigt
3. Les deux reçoivent immédiatement le contrat signé par email

### 5. 📊 Tableau de Bord

**Ce que ça fait :**

- Combien de ventes ce mois-ci
- Les prochains rendez-vous
- Les contrats en attente

**Exemple concret :**
Le manager voit d'un coup d'œil :
- "12 contrats signés ce mois (objectif : 15)"
- "45 rendez-vous prévus cette semaine"
- "230 000€ de chiffre d'affaires"

### 6. 🗂️ Stockage des Documents

**Ce que ça fait :**

- Tous les documents au même endroit
- Retrouvables en 2 clics
- Partagés avec l'équipe

**Exemple concret :**
Besoin du contrat de M. Martin de 2023 ?
1. Taper "Martin"
2. Cliquer sur "Documents"
3. Le contrat apparaît

### 7. 🧮 Simulations Financières

**Ce que ça fait :**

- Économies sur la facture d'électricité
- Retour sur investissement
- Comparaison avec/sans panneaux solaires

**Exemple concret :**
L'app montre à M. Dupont :
- "Facture actuelle : 150€/mois"
- "Avec panneaux solaires : 50€/mois"
- "Économie : 1 200€/an"
- "Rentabilisé en : 11 ans"

---

# 🔧 PARTIE TECHNIQUE (Pour les Développeurs)

## Vue d'Ensemble Technique

### Description Technique
L'application est une plateforme complète de gestion commerciale pour les installations d'énergies renouvelables, principalement orientée vers le photovoltaïque. Elle permet aux commerciaux de gérer l'ensemble du cycle de vente, depuis la prise de rendez-vous jusqu'à la signature électronique des contrats.

#### Fonctionnalités Principales pour l'Utilisateur
- 📅 **Gestion des Rendez-vous** : Planification et suivi des visites commerciales
- 👥 **Gestion des Prospects** : Base de données clients avec historique complet
- 🏠 **Gestion des Bâtiments** : Informations techniques sur les installations
- 📝 **Création de Bons de Commande** : Génération automatique de devis et contrats
- ✍️ **Signature Électronique** : Processus de signature numérique sécurisé
- 💰 **Simulations Financières** : Calculs de rentabilité et financement
- 📊 **Tableaux de Bord** : Suivi des performances commerciales

### Description Technique
Application web full-stack développée en **TypeScript** avec une architecture **microservices**. Le backend Node.js/Express communique avec Microsoft Dataverse (CRM & BDD) et plusieurs APIs tierces. Le frontend est en Next.js 15.

---

## Architecture Technique

### Schéma Global

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND (Next.js 15)                   │
│  ┌──────────────┬──────────────┬──────────────┬──────────────┐│
│  │   Pages      │  Components  │   Services   │   Contexts   ││
│  │  (App Router)│   (React 19) │ (API Clients)│    (Auth)    ││
│  └──────────────┴──────────────┴──────────────┴──────────────┘│
└─────────────────────────────┬───────────────────────────────────┘
                              │ HTTPS/JSON
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND (Node.js/Express)                  │
│  ┌──────────────┬──────────────┬──────────────┬──────────────┐│
│  │   Routes     │   Services   │  Middleware  │    Config    ││
│  │   (REST API) │ (Business)   │ (Auth/Error) │   (Env/DB)   ││
│  └──────────────┴──────────────┴──────────────┴──────────────┘│
└─────────────┬────────────┬────────────┬────────────────────────┘
              │            │            │
              ▼            ▼            ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │  Dataverse   │ │  Contralia   │ │  SharePoint  │
    │     (CRM)    │ │  (Signature) │ │   (Docs)     │
    └──────────────┘ └──────────────┘ └──────────────┘
```


### Flux de Données

1. **Authentification** : JWT avec Azure AD
2. **Communication** : REST API avec JSON
3. **État Client** : React Context + Hooks
4. **Cache** : Aucun système de cache actuellement
5. **Temps Réel** : Polling pour les statuts de signature

---

## Technologies Utilisées

### Backend
| Technologie | Version | Usage |
|------------|---------|--------|
| **Node.js** | 24.3.0 | Runtime JavaScript |
| **TypeScript** | 5.8.3 | Typage statique |
| **Express** | 5.1.0 | Framework web |
| **Azure MSAL** | 3.6.4 | Authentification Azure AD |
| **pdf-lib** | 1.17.1 | Génération de PDF |
| **fast-xml-parser** | 5.2.5 | Parsing XML (Contralia) |
| **jsonwebtoken** | 9.0.2 | Gestion des JWT |
| **multer** | 2.0.2 | Upload de fichiers |
| **axios** | 1.11.0 | Client HTTP |

### Frontend
| Technologie | Version | Usage |
|------------|---------|--------|
| **Next.js** | 15.3.3 | Framework React avec App Router |
| **React** | 19.0.0 | Bibliothèque UI |
| **TypeScript** | 5.x | Typage statique |
| **Tailwind CSS** | 4.x | Framework CSS utility-first |
| **Lucide React** | 0.517.0 | Icônes |
| **OpenLayers** | 10.6.1 | Cartes interactives |
| **Axios** | 1.9.0 | Client HTTP |

### APIs Externes
| Service | Usage | Authentification |
|---------|-------|------------------|
| **Microsoft Dataverse** | CRM principal | OAuth 2.0 (Azure AD) |
| **Contralia** | Signature électronique | Basic Auth |
| **SharePoint** | Stockage documents | OAuth 2.0 (Azure AD) |
| **Azure Logic Apps** | Workflows automatisés | Webhook |

---

## Structure du Projet

### Backend (`/backend`)
```
backend/
├── src/
│   ├── app.ts                 # Configuration Express
│   ├── server.ts              # Point d'entrée serveur
│   ├── config/                # Configurations
│   │   ├── azure.config.ts    # Config Azure AD
│   │   ├── dataverse.config.ts # Config Dataverse
│   │   └── env.config.ts      # Variables d'environnement
│   ├── middleware/            # Middlewares Express
│   │   ├── auth.middleware.ts # Authentification JWT
│   │   ├── error.middleware.ts # Gestion erreurs
│   │   └── validation.middleware.ts # Validation données
│   ├── routes/                # Routes API (15 modules)
│   │   ├── auth.routes.ts     # Authentification
│   │   ├── bdc.routes.ts      # Bons de commande
│   │   ├── contralia.routes.ts # Signature électronique
│   │   └── ...
│   ├── services/              # Logique métier (19 services)
│   │   ├── dataverse.service.ts # Communication CRM
│   │   ├── contralia.service.ts # Gestion signatures
│   │   ├── pdf-generation.service.ts # Génération PDF
│   │   └── ...
│   └── types/                 # Types TypeScript
│       ├── bdc.types.ts       # Types bon de commande
│       ├── contralia.types.ts # Types Contralia
│       └── ...
```

### Frontend (`/frontend`)
```
frontend/
├── src/
│   ├── app/                   # Pages Next.js (App Router)
│   │   ├── layout.tsx         # Layout principal
│   │   ├── page.tsx           # Page d'accueil
│   │   ├── dashboard/         # Tableau de bord
│   │   ├── prospects/         # Gestion prospects
│   │   ├── reservations/      # Gestion RDV
│   │   └── ...
│   ├── components/            # Composants React
│   │   ├── auth/              # Composants authentification
│   │   ├── bdc/               # Composants bon de commande
│   │   │   ├── BonCommandeModal.tsx # Modal principal
│   │   │   ├── PhotovoltaicForm.tsx # Formulaire PV
│   │   │   └── FinancementForm.tsx  # Formulaire financement
│   │   ├── ui/                # Composants UI génériques
│   │   └── ...
│   ├── contexts/              # Contextes React
│   │   └── AuthContext.tsx    # Contexte authentification
│   ├── services/              # Services API
│   │   ├── api.service.ts     # Client API base
│   │   ├── contralia.service.ts # Service Contralia
│   │   └── ...
│   ├── types/                 # Types TypeScript
│   └── hooks/                 # Hooks personnalisés
```

---

## Backend - Architecture et Services

### Services Principaux

#### 1. **DataverseService** (`dataverseFetch.service.ts`)
Gère toute la communication avec Microsoft Dataverse (CRM).

**Fonctionnalités :**
- Construction de requêtes OData
- CRUD sur toutes les entités
- Gestion de l'authentification OAuth
- Support des relations (expand)

**Code clé :**
```typescript
async retrieveMultiple<T>(entityName: string, options?: QueryOptions): Promise<DataverseResponse<T>>
async create<T>(entityName: string, data: any): Promise<T>
async update<T>(entityName: string, id: string, data: any): Promise<T>
```

#### 2. **ContraliaService** (`contralia.service.ts`)
Gère la signature électronique et la génération de documents PDF.

**Fonctionnalités :**
- Création de transactions de signature
- Génération de PDF avec métadonnées
- Ajout de signataires
- URLs de signature/visualisation
- Polling des statuts

#### 3. **PDFGenerationService** (`pdf-generation.service.ts`)
Création de PDF professionnels pour les bons de commande.

**Fonctionnalités :**
- Génération PDF avec pdf-lib
- Ajout de métadonnées Contralia
- Champs de formulaire dynamiques
- Design moderne avec couleurs

#### 4. **AuthService** (`auth.service.ts` + `azureAuth.service.ts`)
Authentification multi-niveaux.

**Flux d'authentification :**
1. Login avec email/password
2. Vérification dans Dataverse
3. Génération JWT
4. Validation Azure AD pour APIs

### Routes API

| Route | Méthode | Description |
|-------|---------|-------------|
| `/api/auth/login` | POST | Connexion utilisateur |
| `/api/bdc` | GET | Liste des bons de commande |
| `/api/bdc` | POST | Création bon de commande |
| `/api/contralia/fill-url` | POST | URL de remplissage PDF |
| `/api/contralia/sign-url` | POST | URL de signature |
| `/api/prospects` | GET/POST | Gestion prospects |
| `/api/bookings` | GET/POST | Gestion rendez-vous |
| `/api/document-genere` | GET/POST | Documents générés |

---

## Frontend - Interface et Composants

### Architecture des Composants

#### Composants Principaux

##### 1. **BonCommandeModal** (`components/bdc/BonCommandeModal.tsx`)
Modal complexe gérant tout le processus de création de bon de commande.

**Étapes du processus :**
1. Sélection famille produit
2. Configuration photovoltaïque
3. Paramètres financement
4. Remplissage PDF (iframe Contralia)
5. Signature électronique (iframe)
6. Visualisation finale

**État interne :**
```typescript
- currentStep: number (1-6)
- fillUrl: string (URL remplissage)
- signUrl: string (URL signature)
- isPollingSignUrl: boolean
- documentId: string
- transactionId: string
```

##### 2. **PhotovoltaicForm** (`components/bdc/PhotovoltaicForm.tsx`)
Formulaire de configuration d'installation photovoltaïque.

**Sections :**
- Configuration panneaux (marque, nombre, puissance)
- Onduleurs (type, nombre, marque)
- Gestionnaire d'énergie
- Services inclus
- Calcul prix automatique

##### 3. **AuthContext** (`contexts/AuthContext.tsx`)
Gestion globale de l'authentification.

```typescript
interface AuthContextType {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (credentials) => Promise<void>;
  logout: () => Promise<void>;
}
```

### Pages Principales

| Page | Route | Description |
|------|-------|-------------|
| **Dashboard** | `/dashboard` | Vue d'ensemble, KPIs, RDV du jour |
| **Prospects** | `/prospects` | Liste et gestion des prospects |
| **Réservations** | `/reservations` | Calendrier et détails RDV |
| **Détail RDV** | `/reservations/[id]` | Fiche complète avec actions |
| **Profil** | `/profile` | Paramètres utilisateur |

### Hooks Personnalisés

- `useAuth()` : Accès au contexte d'authentification
- `useProspects()` : Gestion des prospects avec filtres
- `useBookings()` : Gestion des rendez-vous

---

## Intégrations Tierces

### 1. Microsoft Dataverse (CRM)

**Entités principales :**
- `leads` : Prospects
- `contacts` : Contacts
- `aa1_bon_de_commande_enrs` : Bons de commande
- `aa1_financement_enrs` : Financements
- `aa1_batiments` : Bâtiments
- `bookableresourcebookings` : Rendez-vous
- `aa1_document_generes` : Documents générés

**Configuration :**
```typescript
DATAVERSE_URL=
AZURE_CLIENT_ID=
AZURE_TENANT_ID=
```

### 2. Contralia (Signature Électronique)

**APIs utilisées :**
- `/eDoc/api/document` : Création documents
- `/eDoc/api/document/fillUrl` : URL remplissage
- `/eDoc/api/document/signUrl` : URL signature
- `/Contralia/api/v2/transactions` : Gestion transactions

**Flux de signature :**
1. Génération PDF avec métadonnées
2. Création document dans Contralia
3. Génération URL de remplissage
4. Callback vers Logic App
5. Génération URL de signature
6. Signature par le client
7. Récupération document signé

### 3. SharePoint (Stockage Documents)

**Opérations :**
- Upload documents
- Création dossiers
- Téléchargement fichiers
- Liste documents

### 4. Azure Logic Apps (Workflows)

**Workflows configurés :**
- `CALLBACK_INIT_BDC` : Initialisation signature
- `CALLBACK_TERMI_BDC` : Finalisation signature

---

## Flux Métier Principaux

### 1. Création et Signature d'un Bon de Commande

```mermaid
sequenceDiagram
    participant U as Commercial
    participant F as Frontend
    participant B as Backend
    participant D as Dataverse
    participant C as Contralia
    participant L as Logic App

    U->>F: Ouvre modal bon de commande
    F->>F: Sélection produit (PV)
    F->>F: Configuration installation
    F->>F: Paramètres financement
    F->>B: POST /api/bdc
    B->>D: Création bon de commande
    D-->>B: ID bon de commande
    B->>D: Création financement
    D-->>B: ID financement
    B-->>F: IDs créés

    F->>B: POST /api/contralia/fill-url
    B->>B: Génération PDF (pdf-lib)
    B->>C: Création document
    C-->>B: Document ID
    B->>D: Création document_genere
    B->>C: Génération fillUrl
    C-->>B: URL remplissage
    B-->>F: fillUrl + documentId

    F->>F: Affichage iframe (fillUrl)
    U->>C: Remplissage formulaire
    C->>L: Callback (webhook)
    L->>C: Création transaction
    L->>C: Ajout signataires
    L->>C: Génération signUrl
    L->>D: Mise à jour document_genere

    F->>B: Polling statut signature
    B->>D: GET document_genere
    D-->>B: signUrl disponible
    B-->>F: signUrl

    F->>F: Affichage iframe (signUrl)
    U->>C: Signature électronique
    C->>L: Callback signature
    L->>D: Mise à jour statut

    F->>F: Affichage document final
```

### 2. Gestion des Prospects

**Cycle de vie :**
1. **Création** : Via formulaire ou import
2. **Qualification** : Ajout informations
3. **Rendez-vous** : Planification visite
4. **Opportunité** : Création devis
5. **Conversion** : Signature contrat
6. **Suivi** : Installation et SAV

### 3. Processus de Polling pour les URLs

Le système utilise un polling pour récupérer les URLs de signature :

```typescript
// Polling toutes les 3 secondes
useEffect(() => {
  if (isPollingSignUrl && documentId) {
    const interval = setInterval(async () => {
      const status = await documentGenereService.getSignStatus(documentId);
      if (status?.signUrl) {
        setSignUrl(status.signUrl);
        setIsPollingSignUrl(false);
      }
    }, 3000);
    return () => clearInterval(interval);
  }
}, [isPollingSignUrl, documentId]);
```

---

## Problèmes et Contraintes Techniques

### 🔴 Problèmes Actuel

#### 1. **Absence de Gestion de Cache**
**Problème :** Requêtes répétitives vers Dataverse sans cache

**Impact :** Performance dégradée, quotas API

**Solution proposée :** Implémenter Redis ou cache mémoire

#### 3. **Polling vs WebSockets**
**Problème :** Utilisation de polling pour les statuts temps réel

**Impact :** Charge serveur, latence

**Solution :** Implémenter Socket.io ou SSE

### 🟡 Contraintes Techniques

#### 1. **Dépendance Forte à Dataverse**
- Toutes les données sont dans Dataverse
- Pas de base locale = latence réseau
- Limites de quotas API Microsoft

#### 2. **Complexité du Flux de Signature**
- Multiple services impliqués (Contralia, Logic Apps, Dataverse)
- États intermédiaires difficiles à gérer
- Callbacks asynchrones

#### 3. **Génération PDF Côté Serveur**
- Consommation mémoire importante
- Pas de template engine dédié
- Maintenance difficile du code de génération

### 🟢 Points Forts

#### 1. **Architecture Modulaire**
- Services bien séparés
- Types TypeScript stricts
- Middleware de validation

#### 2. **Sécurité**
- Authentification JWT
- Validation Azure AD
- Sanitization des entrées

#### 3. **UI/UX Moderne**
- Interface réactive
- Composants réutilisables
- Design system cohérent

---

## Guide de Déploiement

### Prérequis

1. **Node.js** 20.x ou supérieur
2. **npm** ou **yarn**
3. **Compte Azure** avec accès à :
   - Azure AD
   - Dataverse
   - SharePoint
   - Logic Apps
4. **Compte Contralia** avec API activée

### Installation Backend

```bash
cd backend
npm install
cp .env.example .env
# Configurer les variables dans .env
npm run build
npm start
```

### Installation Frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local
# Configurer NEXT_PUBLIC_API_URL
npm run build
npm start
```

### Variables d'Environnement Critiques

**Backend (.env) :**
```env
# Azure & Dataverse
AZURE_CLIENT_ID=xxx
AZURE_CLIENT_SECRET=xxx
AZURE_TENANT_ID=xxx
DATAVERSE_URL=https://xxx.crm4.dynamics.com

# Contralia
CONTRALIA_USERNAME=xxx
CONTRALIA_PASSWORD=xxx

# JWT
JWT_SECRET=xxx (générer avec: openssl rand -base64 32)
```

**Frontend (.env.local) :**
```env
NEXT_PUBLIC_API_URL=http://localhost:5002/api
```

### Commandes Utiles

```bash
# Backend
npm run dev        # Mode développement avec hot-reload
npm run lint       # Vérification du code
npm run test:pdf   # Test génération PDF

# Frontend
npm run dev        # Mode développement
npm run lint       # Vérification du code
npm run build      # Build production
```

---

## Métriques et Performance

### Performance Actuelle

| Métrique | Valeur | Objectif |
|----------|--------|----------|
| **Temps de chargement initial** | 3-4s | < 2s |
| **Temps génération PDF** | 2-3s | < 1s |
| **Temps création bon de commande** | 5-7s | < 3s |
| **Taille bundle frontend** | ~2MB | < 1MB |
| **Requêtes API par page** | 5-10 | < 5 |

## Évolutions

### Court Terme (3 mois)
- [ ] Implémentation cache Redis
- [ ] Tests unitaires (Jest)
- [ ] Documentation API (Swagger)

### Moyen Terme (6 mois)
- [ ] WebSockets pour temps réel
- [ ] Dashboard analytics avancé
- [ ] Application mobile (React Native)
- [ ] Multi-tenancy

### Long Terme (12 mois)
- [ ] IA pour recommandations commerciales
- [ ] Intégration IoT capteurs solaires
- [ ] Marketplace partenaires
- [ ] API publique

---

## Conclusion

L'application ENR est une solution complète et moderne pour la gestion commerciale dans le secteur des énergies renouvelables. Malgré quelques défis techniques (format téléphone, performance, polling), l'architecture modulaire et le typage strict offrent une base solide pour l'évolution future.

Les principales forces résident dans l'intégration poussée avec l'écosystème Microsoft et la solution de signature électronique Contralia, permettant un processus commercial entièrement digitalisé.

Les axes d'amélioration prioritaires concernent la performance (cache, optimisation requêtes) et l'expérience utilisateur (temps réel, réactivité).

---

### Ressources
- [Documentation Dataverse](https://docs.microsoft.com/en-us/power-apps/developer/data-platform/)
- [Next.js Documentation](https://nextjs.org/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)