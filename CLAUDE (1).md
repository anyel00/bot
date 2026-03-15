# CLAUDE.md — Règles de développement

## Règles absolues
- Une tâche de TASKS.md à la fois. Cocher avant de passer à la suivante.
- Ne jamais modifier un fichier qui fonctionne pour en réparer un autre.
- Si un bug persiste après 2 tentatives de fix : STOP, expliquer le problème clairement.
- Toujours lire SPEC.md avant de commencer un nouveau module.

## Code
- Python : async partout (python-telegram-bot v20 est async)
- Pas de logique métier dans les handlers → déléguer à des fonctions dans `services/`
- Les états FSM sont des constantes dans `bot/states.py`, jamais des strings en dur
- Toujours utiliser `copy_message` (jamais `forward_message`) pour le bridge anonyme
- Les telegram_id des admins viennent de `.env`, jamais codés en dur

## Base de données
- Toujours faire un snapshot du prix au moment de la commande dans `order_items.unit_price`
- Ne jamais supprimer un produit référencé dans une commande (désactiver seulement)

## Sécurité
- Valider que les callbacks des boutons viennent bien de membres du groupe équipe
- L'interface admin n'est accessible qu'aux telegram_id listés dans ADMIN_TG_IDS

## Stack
- python-telegram-bot v20+
- FastAPI
- SQLAlchemy + SQLite
- HTML/JS vanilla (pas de framework JS)
- Nginx en reverse proxy
