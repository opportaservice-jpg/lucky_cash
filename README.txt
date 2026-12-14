LUCKYCASH — page d'accueil / inscription (base frontend)

Fichiers:
- index.html : page responsive, formulaire visuel et sélecteur de pays personnalisé
- manifest.webmanifest : métadonnées PWA
- sw.js : service worker de base

Installation PWA:
- Servir le dossier à la racine du domaine en HTTPS.
- Ajouter des icônes PNG 192x192 et 512x512 au manifest et leurs chemins.
- Pour iPhone, prévoir les balises apple-touch-icon et les instructions Safari.
- Vérifier les règles PWA du navigateur ciblé.

Important:
Le formulaire n'enregistre pas encore de compte. Il affiche volontairement un message
tant que le flux d'authentification backend n'est pas branché. Les liens /conditions,
/confidentialite et /connexion devront pointer vers les pages réelles.
