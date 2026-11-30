JOURNAL_PROMPTS – PORTFOLIO MARIE DENISE DIALLO
1. Objectif
Centraliser les prompts IA utilisés durant le projet : conception, UI/UX, développement,
DB, sécurité, tests et déploiement.
Règle : prompts courts, précis, techniques et économes en tokens.
2. Historique des prompts
Prompt 01 – Cadrage
Objectif : définir le scope du projet.
Prompt :
Agis comme un expert en Product Design. Réalise le cadrage de mon portfolio :
objectifs, target users, besoins, fonctionnalités, contraintes et sitemap. Prévois un site
public et un Admin sécurisé. Ne suppose aucune information personnelle non fournie.
Livrable : 01_CADRAGE_PORTFOLIO.
Statut : Réalisé.
Prompt 02 – Design System
Objectif : définir l'identité visuelle.
Prompt :
Agis comme un Senior UI/UX Designer. À partir de mon logo, crée un Design System
premium, élégant et épuré. Définis : palette, typography, spacing, grid, composants,
responsive, accessibility et règles d'utilisation du logo. Respecte mon identité visuelle.
Livrable : REGLES_DESIGN.md.
Statut : Réalisé.
Prompt 03 – Architecture projet
Objectif : définir les exigences techniques et fonctionnelles.
Prompt :
Agis comme un Senior Software Architect. Définis l'architecture de mon portfolio avec
Next.js, React, TypeScript, Tailwind CSS, shadcn/ui et Supabase. Prévois FE, BE, DB,
Auth, RLS, Storage et Admin CRUD. Documente les fonctionnalités, la sécurité, les
contraintes et le déploiement Vercel. Aucune fonctionnalité simulée.
Livrable : REGLES_PROJET.md.
Statut : Réalisé.
Prompt 04 – Documentation
Objectif : documenter le projet.
Prompt :
Génère un README.md professionnel et concis présentant le projet, ses objectifs, sa
stack, ses fonctionnalités, son architecture, sa sécurité et son processus de Deploy.
N'invente aucune fonctionnalité déjà réalisée.
Livrable : README.md.
Statut : Réalisé.
3. Prompts à venir
ID Étape Objectif
05 Setup Configurer l'environnement
06 Init Initialiser Next.js
07 Architecture Organiser le code
08 FE Développer l'interface publique
09 Admin Créer le dashboard
10 DB Configurer Supabase
11 Auth/RLS Sécuriser l'accès
12 CRUD Gérer les contenus
13 QA Tester et Debug
14 Deploy Déployer sur Vercel
4. Règles de prompting
Chaque prompt doit respecter ces principes :
• Context : fournir uniquement le contexte utile.
• Role : définir le rôle attendu de l'IA.
• Task : formuler une tâche précise.
• Constraints : préciser les règles à respecter.
• Output : définir le livrable attendu.
• Validation : tester avant de passer à l'étape suivante.
5. Suivi
Pour chaque nouvelle étape, renseigner :
• Prompt utilisé.
• Résultat obtenu.
• Erreurs rencontrées.
• Corrections apportées.
• Statut : Pending, In Progress ou Done.
6. Règle de qualité
Ne jamais sacrifier la qualité, la sécurité ou la compréhension du projet pour réduire les
tokens.
Privilégier les prompts ciblés, éviter les répétitions et réutiliser les documents de
référence comme contexte.