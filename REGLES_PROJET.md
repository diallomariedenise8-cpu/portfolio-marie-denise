# REGLES_PROJET.md
# Portfolio professionnel – Marie Denise Diallo

## 1. Présentation du projet

Créer un portfolio professionnel moderne, élégant, responsive et administrable, présentant le parcours, les compétences, les expériences et les réalisations de Marie Denise Diallo.

Le projet comprend deux espaces :
- Un site public accessible à tous.
- Un espace Admin sécurisé permettant de gérer les contenus du portfolio.

**Objectif principal :** disposer d'un portfolio professionnel déployé en ligne et entièrement modifiable depuis son espace Admin, sans modifier manuellement le code pour chaque mise à jour de contenu.

## 2. Objectifs fonctionnels

- Présenter mon profil professionnel.
- Valoriser mes compétences et mes réalisations.
- Mettre en avant mes projets.
- Présenter mon parcours académique et professionnel.
- Permettre aux recruteurs et visiteurs de me contacter.
- Télécharger mon CV.
- Administrer les contenus depuis un dashboard sécurisé.

## 3. Stack technique

| Technologie | Utilisation |
|---|---|
| Next.js | Framework principal |
| React | Construction des interfaces |
| TypeScript | Typage et fiabilité du code |
| Tailwind CSS | Styling et responsive |
| shadcn/ui | Composants UI |
| Supabase | Backend et DB |
| PostgreSQL | Base de données relationnelle |
| Supabase Auth | Authentification |
| Supabase Storage | Stockage des fichiers et images |
| Git | Versioning |
| GitHub | Hébergement du code source |
| Vercel | Déploiement |

## 4. Architecture générale

Le projet doit respecter une architecture claire et maintenable.

### 4.1 Frontend (FE)

Le FE correspond à la partie visible et interactive de l'application.

Il comprend :
- Le site public.
- Les pages de présentation.
- Les sections de compétences et projets.
- Les formulaires.
- Le dashboard Admin.
- Les interfaces de gestion.

### 4.2 Backend (BE)

Le BE gère les traitements et les échanges avec la DB.

Il comprend :
- La récupération des données.
- L'enregistrement des modifications.
- La validation des données.
- Les opérations CRUD.
- La gestion des accès.
- La protection des opérations sensibles.

### 4.3 Database (DB)

La DB utilise PostgreSQL via Supabase.

Les données doivent être structurées dans des tables relationnelles adaptées aux contenus du portfolio.

Les principales entités à prévoir :
- Profile
- About
- Skills
- Projects
- Experiences
- Education
- Social Links
- Contact Messages
- Site Settings

Les relations, contraintes, clés primaires et clés étrangères doivent être définies correctement.

## 5. Site public

Le site public doit comprendre les pages et sections suivantes :

### 5.1 Accueil
- Hero section.
- Nom et présentation professionnelle.
- Photo ou visuel de profil.
- Appel à l'action.
- Accès aux projets et au contact.

### 5.2 À propos
- Présentation personnelle.
- Parcours.
- Objectifs professionnels.

### 5.3 Compétences
- Compétences techniques.
- Compétences digitales.
- Compétences créatives.
- Compétences transversales.

### 5.4 Projets
Présenter les projets avec :
- Titre.
- Description.
- Image ou galerie.
- Contexte.
- Objectifs.
- Rôle.
- Outils utilisés.
- Livrables.
- Résultats ou apprentissages.

Projets à intégrer :
- JOJ Dakar 2026.
- TOK TOK.
- Desmos Digital.
- Projets audiovisuels.
- Projets UX/UI.

Ne jamais inventer de missions, de résultats ou de responsabilités. Utiliser uniquement les informations confirmées.

### 5.5 Expériences et formation
- Expériences professionnelles.
- Formations.
- Certifications.
- Parcours académique.

### 5.6 Contact
- Formulaire de contact fonctionnel.
- Adresse e-mail professionnelle.
- Réseaux sociaux.
- Liens de contact.

### 5.7 CV
- Présentation du CV.
- Bouton de téléchargement.
- Gestion du fichier depuis l'Admin.

### 5.8 Autres pages
- Page détaillée de chaque projet.
- Page 404 personnalisée.
- Pages légales si nécessaires.

## 6. Espace Admin

L'Admin doit être privé, sécurisé et accessible uniquement aux utilisateurs autorisés.

### 6.1 Authentification
- Connexion.
- Déconnexion.
- Gestion de session.
- Protection des routes Admin.
- Accès réservé à un compte autorisé.

Aucune inscription publique ne doit permettre à un visiteur de devenir administrateur.

### 6.2 Dashboard
- Vue d'ensemble.
- Statistiques utiles.
- Accès rapide aux modules.
- Navigation claire.

### 6.3 Gestion du profil
- Modifier le nom.
- Modifier le titre professionnel.
- Modifier la présentation.
- Modifier la photo.
- Modifier les informations personnelles publiques.

### 6.4 Gestion des compétences
- Ajouter.
- Modifier.
- Supprimer.
- Organiser.
- Publier ou masquer.

### 6.5 Gestion des projets
- Ajouter un projet.
- Modifier un projet.
- Supprimer un projet.
- Ajouter des images.
- Modifier les descriptions.
- Gérer les catégories.
- Gérer l'ordre d'affichage.
- Publier ou enregistrer en brouillon.
- Confirmer avant suppression.

### 6.6 Gestion des expériences et formations
- Ajouter.
- Modifier.
- Supprimer.
- Organiser chronologiquement.
- Publier ou masquer.

### 6.7 Gestion du contact et des réseaux sociaux
- Modifier les coordonnées publiques.
- Modifier les liens sociaux.
- Consulter les messages reçus.

### 6.8 Gestion du CV
- Ajouter un fichier.
- Remplacer le CV.
- Supprimer le fichier.
- Gérer le lien de téléchargement.

### 6.9 Paramètres et SEO
- Modifier les informations générales du site.
- Gérer les métadonnées.
- Modifier les titres et descriptions SEO.
- Gérer les paramètres d'affichage utiles.

## 7. CRUD

CRUD signifie :
- Create : créer.
- Read : lire.
- Update : modifier.
- Delete : supprimer.

Les modules administrables doivent proposer les opérations CRUD nécessaires.

Toute modification enregistrée doit être persistée dans Supabase et reflétée sur le site public.

Aucune fonctionnalité ne doit être simulée avec des données fictives présentées comme réelles.

## 8. Sécurité

La sécurité est une exigence obligatoire.

### 8.1 Auth
- Utiliser Supabase Auth.
- Protéger les routes privées.
- Vérifier les sessions.
- Réserver les actions Admin aux utilisateurs autorisés.

### 8.2 RLS
RLS signifie Row Level Security.

Activer RLS sur les tables concernées et définir des policies adaptées.

Principes :
- Les visiteurs peuvent uniquement lire les contenus publiés.
- Seul l'administrateur autorisé peut créer, modifier ou supprimer les contenus.
- Les messages privés ne doivent pas être accessibles publiquement.
- Les permissions doivent être vérifiées côté serveur et dans Supabase.

### 8.3 Protection des données
- Ne jamais exposer la clé `service_role` dans le frontend.
- Utiliser les variables d'environnement.
- Valider les entrées utilisateur.
- Contrôler les fichiers uploadés.
- Limiter les accès aux données sensibles.
- Ne pas stocker de secrets dans GitHub.

## 9. Supabase Storage

Utiliser Supabase Storage pour les fichiers et médias.

Prévoir une organisation logique pour :
- Photos de profil.
- Images des projets.
- Documents et CV.
- Autres médias nécessaires.

Définir les règles d'accès et les permissions adaptées à chaque type de fichier.

## 10. UI/UX et Responsive

Respecter strictement le document `REGLES_DESIGN.md`.

Principes :
- Design premium, élégant et épuré.
- Cohérence avec le logo personnel.
- Interface intuitive.
- Hiérarchie visuelle claire.
- Navigation simple.
- Responsive Design.
- Accessibilité.
- Animations discrètes et utiles.

Tester l'affichage sur :
- Desktop.
- Tablette.
- Mobile.

Le site public et l'Admin doivent conserver une cohérence visuelle.

## 11. SEO et performance

Prévoir :
- Titres et descriptions SEO.
- Structure sémantique HTML.
- URLs propres.
- Images optimisées.
- Chargement performant.
- Métadonnées adaptées.
- Accessibilité des contenus.
- Gestion des erreurs et pages inexistantes.

## 12. Qualité et tests (QA)

QA signifie Quality Assurance, c'est-à-dire l'assurance qualité.

Tester progressivement :
- Navigation.
- Responsive.
- Formulaires.
- Connexion et déconnexion.
- Protection des routes.
- CRUD.
- Upload des fichiers.
- Policies RLS.
- Synchronisation Admin/site public.
- Gestion des erreurs.
- Performance.

Corriger les erreurs avant de passer à l'étape suivante.

## 13. Git et organisation du code

Utiliser Git pour suivre les modifications.

Bonnes pratiques :
- Commits réguliers et explicites.
- Noms de fichiers cohérents.
- Composants réutilisables.
- Séparation des responsabilités.
- Code lisible et maintenable.
- Pas de duplication inutile.
- Variables d'environnement exclues du dépôt.

Le code source doit être hébergé sur GitHub.

## 14. Déploiement

Utiliser Vercel pour le déploiement.

Étapes :
1. Préparer le projet local.
2. Vérifier le fonctionnement.
3. Versionner le code avec Git.
4. Publier le repository sur GitHub.
5. Connecter GitHub à Vercel.
6. Configurer les variables d'environnement.
7. Déployer.
8. Tester le site en production.

Vérifier le bon fonctionnement du site public, de l'Admin et de Supabase après déploiement.

## 15. Documentation obligatoire

Les documents de référence du projet sont :

- `README.md`
- `REGLES_DESIGN.md`
- `REGLES_PROJET.md`
- `JOURNAL_PROMPTS.md`

Ils doivent être conservés et mis à jour pendant le développement.

## 16. Méthode de travail

Développer le projet par étapes :

1. Setup : préparation de l'environnement.
2. Init : initialisation Next.js.
3. Architecture : organisation du code.
4. FE : interface publique.
5. Admin : dashboard.
6. DB : configuration Supabase.
7. Auth/RLS : sécurité.
8. CRUD : gestion des contenus.
9. QA : tests et corrections.
10. Deploy : mise en ligne.

Chaque étape doit être validée avant de passer à la suivante.

## 17. Règles de qualité

- Ne pas inventer d'informations personnelles.
- Ne pas simuler les fonctionnalités.
- Ne pas négliger la sécurité.
- Ne pas exposer les données sensibles.
- Respecter le Design System.
- Écrire du code maintenable.
- Tester chaque fonctionnalité.
- Documenter les décisions importantes.
- Privilégier la qualité à la rapidité.

## 18. Critère final de réussite

Le projet sera considéré comme terminé lorsque :

- Le site public est fonctionnel.
- Le design est cohérent et responsive.
- Les projets et informations sont administrables.
- L'Admin est sécurisé.
- Supabase fonctionne correctement.
- Les règles RLS sont vérifiées.
- Les opérations CRUD sont fonctionnelles.
- Les fichiers et images sont correctement gérés.
- Le site est déployé sur Vercel.
- La documentation est à jour.

**Règle fondamentale :** toute modification effectuée dans l'espace Admin doit être réellement enregistrée et visible sur le site public, après les règles de publication prévues.