# Persona — Site vitrine + chatbot

Page vitrine **premium éditoriale** (palette crème · rose bonbon · marron) présentant Persona, avec le **chatbot Groq embarqué** (widget officiel `@n8n/chat`) déjà branché sur le backend n8n.

## Contenu
- `index.html` — le site complet (HTML + CSS + JS, autonome, aucune dépendance à builder).

## Ce qui est déjà fait & testé
- Le widget de chat est connecté au **webhook de production** du Chat Trigger Persona :
  `https://n8n-production-be53.up.railway.app/webhook/f0aeb9c7-c5de-4011-8087-f1a50cbc0f6c/chat`
- Le workflow **Chat est activé** (publié) côté n8n, et le **CORS est ouvert** (`allowedOrigins: *`).
- Test bout-en-bout validé : un message envoyé depuis un domaine externe reçoit bien la réponse de l'agent.
- L'accueil du bot a été rendu plus **funny / chaleureux** (avec un petit menu de suggestions), **sans toucher** aux règles de sécurité et anti-fraude.

## Déploiement sur Vercel (recommandé)
1. Place `index.html` à la racine d'un dossier (ou de ce dépôt).
2. Sur https://vercel.com → *Add New… → Project* → importe le dossier/dépôt.
3. Aucune configuration de build nécessaire (site statique). Déploie.
4. Ton site est en ligne — le chat fonctionne immédiatement.

Alternative ultra-rapide : `npx vercel --prod` depuis le dossier, ou glisser-déposer le dossier sur Vercel.

## Confirmer / changer l'URL du chat
L'URL du webhook est définie en haut du `<script type="module">` dans `index.html` (constante `PERSONA_WEBHOOK`). Pour la retrouver dans n8n : ouvre le node **« Persona Chat Trigger »** → copie l'URL de chat de **production**. Remplace la constante si besoin.

## Sécurité : à faire avant la vraie prod
Aujourd'hui `allowedOrigins` est `*` (pratique pour tester depuis n'importe où). Une fois le domaine Vercel connu, **restreins le CORS** : dans le node Chat Trigger → *Options → Allowed Origins (CORS)* → mets ton domaine, ex. `https://persona.vercel.app`.

## Personnalisation rapide
- **Couleurs / thème** : tout est dans les variables CSS `:root` en haut du fichier (`--cream`, `--rose`, `--rose-deep`, `--cocoa`, `--mocha`, et les `--chat--*` pour le widget).
- **Textes** : directement dans le HTML des sections (hero, concept, étapes, capacités, FAQ).
- **Message d'accueil du chat** : dans `createChat({ initialMessages: [...] })` (et côté n8n dans le node Chat Trigger pour la page hébergée).
