# Politique de sécurité — Zenith Dice

## Protection des comptes & données
- Authentification exclusivement via **Google OAuth 2.0 (Firebase Authentication)**.
- Règles **Cloud Firestore** strictes : chaque joueur accède uniquement à son document `/users/{uid}`, les écritures de la Ligue Mondiale sont validées contre la triche, et tout autre chemin est bloqué par défaut.
- Protection XSS côté client sur tous les pseudos, emails et avatars synchronisés.
- Aucun secret serveur ni clé privée n'est stocké dans ce dépôt.

## Propriété intellectuelle
L'ensemble des ressources, du code et des visuels de **Zenith Dice** est la propriété exclusive de **Zenith Games**. Toute redistribution non autorisée est interdite.
