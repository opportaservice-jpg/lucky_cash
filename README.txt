LUCKCASH — PAGE D'INSCRIPTION

Contenu :
- index.html : page d'inscription (page d'accueil du site)
- css/index.css : styles
- js/index.js : appel serveur et affichage des identifiants
- manifest.json + service-worker.js : base PWA
- icons/luckcash.svg : icône vectorielle

API :
La page appelle l'Edge Function LUCKCASH existante :
https://kbfnuyojfmhohdbhmmyx.supabase.co/functions/v1/luckcash-auth
Aucune clé Supabase n'est intégrée au navigateur.

À fournir avant publication :
- conditions-generales.html
- confidentialite.html
- connexion.html (lien « Se connecter »)

Déployer le site en HTTPS pour activer la PWA.
