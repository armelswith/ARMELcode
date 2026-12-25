ARMELcode — Jeu de frappe spatial (PC & mobile)
================================================

Un seul fichier : index.html. Aucune installation, aucun compte, aucune connexion internet requise.

EN LIGNE
- Lien principal : https://armelcode.netlify.app/ (Netlify, gratuit)
- Lien de secours : https://armelswith.github.io/ARMELcode/ (GitHub Pages, gratuit)
- Code source : https://github.com/armelswith/ARMELcode

COMMENT JOUER
- Sur ordinateur : double-clique sur index.html (Chrome, Edge, Firefox, Safari). Le jeu se joue au clavier physique (AZERTY).
- Sur téléphone / tablette : ouvre index.html dans le navigateur, puis tape directement sur les touches du clavier affiché à l'écran. Le clavier tactile est centré, sans décalage, avec des touches de largeur égale. Le bouton « Effacer » corrige la dernière lettre.
- Pour y jouer en ligne : dépose le dossier ARMELcode (index.html, et _headers si l'hébergeur les gère) sur n'importe quel hébergement de fichiers statiques (Netlify, Vercel, GitHub Pages, o2switch...). Aucune configuration serveur n'est nécessaire : tout est dans le fichier.

CONTENU
- Un seul profil de jeu : interface en français et clavier AZERTY (les mots des 4 langues sont mélangés automatiquement).
- Mots mélangés selon le niveau (dans les 2 modes) :
  * niveau 1 : séries de 7 mots = 4 français + 1 anglais + 1 espagnol + 1 italien ;
  * niveau 2 : séries de 8 mots = 3 français + 2 anglais + 2 espagnols + 1 italien ;
  * niveau 3 et plus : séries de 8 mots = 2 français + 2 anglais + 2 espagnols + 2 italiens.
  Dans chaque série, une même langue ne sort jamais deux fois de suite.
- 2 modes : Apprentissage et Arcade (vitesse, 3 vies, vagues sans fin).
- Apprentissage : les vaisseaux arrivent par lots de 2 ou 3 mots au début, puis de plus en plus nombreux à chaque niveau (jusqu'à 6). Le jeu cible les touches que tu maîtrises le moins.
- Arcade : 3 vies, des vaisseaux de plus en plus nombreux et rapides.
- Explosions : chaque mot détruit explose en grosses particules, ondes de choc et lettres projetées dans tous les sens.
- Ralenti : quand un mot est tapé, les autres vaisseaux déjà en vol ralentissent un instant (environ 1,3 seconde) avant de reprendre leur vitesse.
- La difficulté augmente à chaque niveau : mots plus longs, vaisseaux plus rapides et plus nombreux.
- Au début d'une partie en Apprentissage, une petite notification rappelle le fonctionnement (mots par lots, 4 langues mélangées selon le niveau).
- Le clavier visuel met en évidence la touche à taper et le doigt à utiliser ; sur téléphone, les touches de l'écran sont actives.
- Les records et statistiques par touche sont enregistrés uniquement dans le navigateur (localStorage).

SÉCURITÉ ET VIE PRIVÉE
- Aucune donnée n'est envoyée : pas de compte, pas de cookie, pas de publicité, pas de statistiques, aucun script ni fichier externe. Tout fonctionne dans le navigateur.
- Politique de sécurité du contenu (CSP) stricte : seuls le script et les styles du fichier sont autorisés ; toute connexion réseau, tout objet externe, tout cadre ou formulaire non prévu est bloqué.
- Le fichier _headers ajoute des en-têtes HTTP de sécurité sur Netlify : CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, HSTS, Cross-Origin-Opener-Policy, Cross-Origin-Resource-Policy, frame-ancestors. Sur GitHub Pages, qui ne permet pas de régler les en-têtes, la CSP reste assurée par la balise <meta> du fichier.
- Le badge « Powered by Netlify » est imposé par l'hébergement gratuit ; c'est le seul élément ajouté en ligne (sur Netlify), et il fonctionne avec la CSP.
- Données locales assainies à la lecture : seules les 26 lettres et les confusions de touches valides sont acceptées, les nombres sont bornés, le profil est forcé sur le français AZERTY.
- Tout texte affiché est échappé : aucune injection HTML n'est possible depuis le stockage local.

Compatibilité : Chrome, Edge, Firefox, Safari récents (ordinateur, Android, iPhone/iPad).
