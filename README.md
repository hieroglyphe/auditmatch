# AuditMatch — Frontend Next.js

Plateforme de mise en relation entre entreprises certifiées ISO 27001 et auditeurs internes qualifiés.

## Stack technique

- **Framework** : Next.js 14 (App Router)
- **Base de données** : PostgreSQL via Supabase + Prisma ORM
- **Auth** : JWT stocké en cookie httpOnly
- **Styles** : Tailwind CSS
- **Déploiement** : Vercel

## Structure du projet

```
auditmatch/
├── app/
│   ├── api/              ← Routes API (backend)
│   │   ├── auth/         ← login, register, logout, me
│   │   ├── auditors/     ← recherche, détail
│   │   ├── matches/      ← mise en relation, messages
│   │   ├── reviews/      ← avis clients
│   │   ├── auditor/      ← profil auditeur
│   │   └── admin/        ← validation profils
│   ├── auth/             ← Pages connexion / inscription
│   ├── search/           ← Espace client : recherche
│   ├── messages/         ← Espace client : messagerie
│   ├── missions/         ← Espace client : suivi missions
│   ├── account/          ← Espace client : compte
│   ├── auditor/          ← Espace auditeur
│   └── admin/            ← Interface admin
├── components/
│   └── layout/Topbar.tsx ← Barre de navigation
├── lib/
│   ├── prisma.ts         ← Client Prisma (singleton)
│   ├── supabase.ts       ← Client Supabase
│   └── auth.ts           ← JWT, hash, verify
├── prisma/
│   └── schema.prisma     ← Schéma base de données
├── types/
│   └── index.ts          ← Types TypeScript
└── .env.example          ← Variables d'environnement à copier
```

## Installation locale

### 1. Cloner et installer les dépendances

```bash
git clone https://github.com/VOTRE-NOM/auditmatch.git
cd auditmatch
npm install
```

### 2. Configurer les variables d'environnement

```bash
cp .env.example .env
# Éditer .env avec vos vraies valeurs (Supabase, JWT_SECRET)
```

### 3. Initialiser la base de données

```bash
npx prisma migrate dev --name init
npx prisma generate
```

### 4. Lancer en développement

```bash
npm run dev
# → http://localhost:3000
```

### 5. Créer un compte admin (optionnel)

Dans Supabase Table Editor → table `users` → modifier le `role` d'un utilisateur existant à `ADMIN`.

## Déploiement sur Vercel

1. Pousser ce dossier sur GitHub
2. Sur vercel.com → Import project → sélectionner le repo
3. Ajouter les variables d'environnement dans Vercel Settings
4. Deploy

## Variables d'environnement requises

| Variable | Où la trouver |
|---|---|
| `DATABASE_URL` | Supabase → Settings → Database → URI |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → Settings → API → URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase → Settings → API → anon public |
| `JWT_SECRET` | Générer une chaîne aléatoire (min. 32 caractères) |

## Modèle économique

Commission de **8%** prélevée sur les honoraires de chaque mise en relation aboutie.
Le taux est configurable dans `prisma/schema.prisma` → champ `commissionRate`.
