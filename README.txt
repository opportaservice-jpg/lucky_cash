LUCKCASH — page d'inscription (front-end)

Fichiers :
- index.html
- css/inscription.css
- js/inscription.js
- manifest.json
- service-worker.js
- icons/icon.svg

IMPORTANT — connexion serveur :
Le navigateur envoie l'inscription en POST vers /api/luckcash/auth.
Cette route doit être créée sur votre serveur et appeler la fonction Supabase
luckcash-auth côté serveur. Ne mettez aucune clé Supabase dans ces fichiers.

Pour respecter une session protégée :
- le serveur doit recevoir la réponse de luckcash-auth ;
- il doit placer session_token dans un cookie HttpOnly; Secure; SameSite=Lax ;
- il doit retirer session_token de la réponse JSON envoyée au navigateur ;
- les routes serveur des autres fonctions doivent lire ce cookie et transmettre
  le jeton aux fonctions LUCKCASH côté serveur.
Le JavaScript fourni n'enregistre aucun jeton dans localStorage.

Installation :
- Hébergez le site en HTTPS à la racine du domaine pour que les chemins /... fonctionnent.
- Android/Chrome : le navigateur affichera la possibilité d'installation lorsque
  les critères PWA sont remplis. L'utilisateur confirme avec le bouton.
- iPhone/iPad : Safari ne permet pas de déclencher automatiquement la fenêtre
  native ; la page affiche les instructions « Partager » > « Sur l’écran d’accueil ».
- L'installation n'est jamais imposée et ne bloque pas l'inscription.

Le point d'accès /api/luckcash/auth est un exemple de route serveur à implémenter,
pas une route déjà déployée.

Mise à jour du design (noir et or) :
- La page d'inscription s'appelle maintenant index.html (page d'accueil du site).
- Le bouton « Accéder à mon compte » pointe vers /connexion.html (à créer).
- Le champ « Code promo » est envoyé au serveur sous le nom promo_code uniquement s'il est rempli :
  la route /api/luckcash/auth doit l'accepter ou l'ignorer.
- Devise : Franc CFA (XOF), affichée en lecture seule.
