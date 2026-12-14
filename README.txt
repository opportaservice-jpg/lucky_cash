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

--- Version 2 (design noir et or) ---
- Logo, thème noir/or, bonus 100 %, devise, code promo, cases 18 ans et CGU.
- Écran de réussite avec identifiant joueur et bouton Copier.
- Mot de passe : 8 caractères minimum (maximum 64).
- Le serveur DOIT revérifier is_adult, accepted_terms, le code promo et l'e-mail.
- Icônes PNG 192/512 pour l'installation Android ; service worker en « réseau d'abord ».
- Lien « Se connecter » : /connexion.html (à adapter à votre page de connexion).
- Page principale : index.html (ouverte à la racine du site). Après inscription, le bouton mène à /connexion.html.
