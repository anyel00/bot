# SPEC.md — Telegram Order Bot

## Vue d'ensemble

Bot Telegram en Python avec deux modules :
1. **Centrale de commande** — flow de commande client → relais équipe → livraison anonyme
2. **Mini App** — catalogue produits web intégré à Telegram, avec panier

Stack : `python-telegram-bot v20` (async), `FastAPI`, `SQLite`, `HTML/JS vanilla`, `Nginx`, un seul VPS.

---

## MODULE 1 — Centrale de commande

### 1.1 Flow client (FSM — machine à états)

```
[START / bouton Acheter depuis Mini App]
        ↓
[ÉTAT : PANIER]
  → Affiche le récapitulatif du panier (produits, quantités, prix total)
  → Boutons : ✅ Confirmer la commande | 🛍️ Modifier le panier
        ↓
[ÉTAT : ASK_ADDRESS]
  → "À quelle adresse souhaitez-vous être livré ?"
  → Client envoie un message texte libre
        ↓
[ÉTAT : CONFIRM]
  → Récap final :
      Produits : [liste]
      Total : XX€
      Adresse : [adresse saisie]
  → Boutons : ✅ Confirmer | ❌ Annuler
        ↓
[ÉTAT : WAITING_ACCEPTANCE]
  → "Votre commande est envoyée à notre équipe, en attente de confirmation..."
  → Commande créée en BDD (statut : PENDING)
  → Message envoyé dans le groupe équipe (voir 1.2)
        ↓
[ÉTAT : ACTIVE]  ← déclenché quand un livreur accepte
  → "✅ Votre commande a été acceptée ! Vous pouvez suivre votre livraison ici."
  → Ouverture du bridge de messagerie anonyme (voir 1.3)
        ↓
[ÉTAT : DELIVERED]  ← déclenché quand le livreur marque "livré"
  → "📦 Votre commande a été livrée. Merci !"
  → Commande fermée en BDD

[ÉTAT : CANCELLED]  ← si client annule OU équipe refuse
  → "Votre commande a été annulée."
```

**Règles FSM :**
- Un client ne peut avoir qu'une commande active à la fois
- Si le client envoie un message hors contexte → rappel de l'état en cours
- Timeout WAITING_ACCEPTANCE : pas de timeout automatique (manuel)

---

### 1.2 Relais vers le groupe équipe

Quand une commande est confirmée par le client, le bot envoie un message dans le groupe équipe :

```
🛒 NOUVELLE COMMANDE #0042

Produits :
  • Produit A x2 — 10€
  • Produit B x1 — 8€

💰 Total : 18€
📍 Adresse : [adresse du client]
🕐 Reçue à : 14h32

[✅ Accepter]  [❌ Refuser]
```

**Comportement sur Accept/Refus :**
- Un livreur clique **Accepter** →
  - Message du groupe mis à jour : `✅ Pris par [prénom du livreur]` (boutons disparaissent)
  - Commande BDD → statut `ACCEPTED`, `livreur_id` enregistré
  - Client notifié (voir 1.1 ÉTAT ACTIVE)
  - Bridge anonyme ouvert entre client et ce livreur
- Un livreur clique **Refuser** →
  - Le message reste avec les boutons pour les autres
  - Log discret (pas de notification visible)
- Si tous refusent → admin peut gérer manuellement (pas d'auto-cancel)

**Identité des livreurs dans le groupe :**
- Chaque membre du groupe est enregistré en BDD (telegram_id → prénom affiché)
- Seul le prénom est utilisé (ex : "Pris par Karim")

---

### 1.3 Bridge de messagerie anonyme client ↔ livreur

**Principe :** le bot fait le relais — ni le client ni le livreur ne voient le Telegram ID de l'autre.

**Ce que chacun peut faire :**

| Action | Client | Livreur |
|--------|--------|---------|
| Envoyer un message texte | ✅ | ✅ |
| Envoyer une photo | ✅ | ✅ |
| Annuler la commande | ✅ | ❌ |
| Marquer "livré" | ❌ | ✅ |

**Mécanique du bridge :**
- Tout message du client → bot le `copy_message` vers le livreur avec préfixe `📦 Client :`
- Tout message du livreur → bot le `copy_message` vers le client avec préfixe `🚴 Livreur :`
- Seuls les types `text` et `photo` sont relayés (les autres types sont ignorés avec message d'erreur doux)
- Le livreur voit une conversation avec le bot, jamais le vrai username du client

**Actions spéciales :**
- Client envoie `/annuler` ou clique bouton **❌ Annuler ma commande** →
  - Confirmation demandée ("Êtes-vous sûr ?")
  - Si oui : commande annulée, livreur notifié, groupe mis à jour
- Livreur clique bouton **📦 Marquer comme livré** (bouton persistant dans son chat) →
  - Commande BDD → statut `DELIVERED`
  - Client notifié (voir 1.1 ÉTAT DELIVERED)
  - Bridge fermé (messages ignorés après)

---

## MODULE 2 — Mini App (Telegram Web App)

### 2.1 Interface client

**Page principale — Catalogue**
- Liste des fiches produit disponibles (publiées)
- Chaque fiche affiche : photo, nom, prix de base (prix de la première option)
- Badge **SOLD OUT** sur les fiches indisponibles (toujours visibles, non commandables)
- Clic → ouvre la fiche détail

**Page fiche produit**
- 1 photo (full width)
- Nom du produit
- Description
- Options de quantité sous forme de boutons à sélectionner (ex : "500g", "1kg", "2kg") — définies dans le backend par produit
- Prix correspondant à la quantité sélectionnée (mis à jour dynamiquement)
- Bouton **🛒 Ajouter au panier** (grisé si aucune option sélectionnée, ou si produit sold out)
- Badge **SOLD OUT** visible sur la fiche si le produit est marqué indisponible → bouton désactivé
- Bouton retour → revient au catalogue

**Page panier**
- Liste des produits ajoutés avec quantités et sous-totaux
- Bouton modifier la quantité de chaque ligne
- Bouton supprimer une ligne
- Total calculé
- Bouton **✅ Commander** → ferme la Mini App et ouvre la conversation bot avec le panier pré-rempli (via `sendData()`)

**Navigation :**
- Bouton retour natif Telegram (header)
- Panier accessible depuis n'importe quelle page (icône en haut à droite avec badge quantité)

---

### 2.2 Interface admin (backend)

Accessible uniquement via URL privée (ou commande bot `/admin` réservée à certains telegram_id).

**Fonctionnalités :**
- Lister tous les produits (publiés, brouillons, sold out)
- Créer une fiche produit : nom, description, photo (upload), options de quantité+prix (ex: "500g → 5€", "1kg → 9€", "2kg → 16€" — lignes ajoutables dynamiquement)
- Modifier une fiche produit
- Publier / dépublier (toggle)
- Marquer **Sold Out** / Disponible (toggle indépendant de la publication — un produit peut être publié mais sold out)
- Supprimer

**Pas d'auth complexe** : liste blanche de `telegram_id` admins définie dans la config.

---

## MODULE 3 — Historique des commandes

### Côté client (via bot)
Commande `/historique` dans le bot :
```
📦 Vos commandes

Total passées : 12
  ✅ Livrées    : 10
  ❌ Annulées   : 2

Dernière commande : il y a 3 jours
```
Simple, pas de détail des articles — juste les compteurs.

### Côté équipe / admin (via bot ou admin panel)
Commande `/stats` dans le groupe (admins seulement) :
```
📊 Statistiques commandes

Total reçues   : 87
✅ Livrées      : 74
❌ Annulées     : 8
⏳ En cours     : 5

📅 Aujourd'hui : 3 commandes
```

### Ce qui est stocké pour permettre ces stats
Rien de supplémentaire — les données sont déjà dans la table `orders` (status + created_at + client_tg_id). Les compteurs sont calculés à la volée par des requêtes SQL simples.

---

### Table `products`
```sql
id           INTEGER PRIMARY KEY
name         TEXT NOT NULL
description  TEXT
photo_path   TEXT           -- chemin local du fichier image
is_published BOOLEAN DEFAULT FALSE
is_sold_out  BOOLEAN DEFAULT FALSE  -- indépendant de is_published
created_at   DATETIME
updated_at   DATETIME
```

### Table `product_options`
```sql
id         INTEGER PRIMARY KEY
product_id INTEGER REFERENCES products(id)
label      TEXT NOT NULL    -- ex: "500g", "1kg", "2kg"
price      REAL NOT NULL    -- prix pour cette option
sort_order INTEGER DEFAULT 0  -- ordre d'affichage
```

### Table `orders`
```sql
id            INTEGER PRIMARY KEY
client_tg_id  INTEGER NOT NULL   -- telegram_id du client
livreur_tg_id INTEGER            -- rempli quand accepté
status        TEXT               -- PENDING / ACCEPTED / DELIVERED / CANCELLED
address       TEXT
total_price   REAL
group_message_id INTEGER         -- id du message dans le groupe équipe
created_at    DATETIME
updated_at    DATETIME
```

### Table `order_items`
```sql
id               INTEGER PRIMARY KEY
order_id         INTEGER REFERENCES orders(id)
product_id       INTEGER REFERENCES products(id)
product_option_id INTEGER REFERENCES product_options(id)
option_label     TEXT NOT NULL   -- snapshot du label au moment de la commande
unit_price       REAL NOT NULL   -- snapshot du prix au moment de la commande
```

### Table `team_members`
```sql
telegram_id INTEGER PRIMARY KEY
first_name  TEXT NOT NULL
is_admin    BOOLEAN DEFAULT FALSE
is_active   BOOLEAN DEFAULT TRUE
```

---

## Architecture des fichiers

```
project/
├── SPEC.md
├── TASKS.md
├── CLAUDE.md
├── .env                        # BOT_TOKEN, GROUP_ID, ADMIN_IDS, etc.
├── requirements.txt
│
├── bot/
│   ├── main.py                 # point d'entrée, initialisation bot
│   ├── handlers/
│   │   ├── order_flow.py       # FSM commande client (ConversationHandler)
│   │   ├── team_actions.py     # callbacks Accept/Refus depuis le groupe
│   │   └── bridge.py          # relais messages anonymes
│   ├── keyboards.py            # tous les InlineKeyboardMarkup
│   └── states.py               # constantes des états FSM
│
├── api/
│   ├── main.py                 # FastAPI app
│   ├── routes/
│   │   ├── products.py         # CRUD produits
│   │   └── orders.py           # lecture commandes (optionnel)
│   ├── models.py               # modèles SQLAlchemy
│   └── database.py             # connexion SQLite
│
├── miniapp/
│   ├── index.html              # catalogue
│   ├── product.html            # fiche produit
│   ├── cart.html               # panier
│   ├── admin.html              # interface admin
│   ├── style.css
│   └── app.js                  # logique JS, appels API, Telegram WebApp SDK
│
└── media/
    └── products/               # photos uploadées
```

---

## Variables d'environnement (.env)

```
BOT_TOKEN=...
GROUP_CHAT_ID=...           # ID du groupe équipe
ADMIN_TG_IDS=123456,789012  # IDs des admins (séparés par virgule)
API_BASE_URL=https://mondomaine.com/api
MINIAPP_URL=https://mondomaine.com/miniapp
DATABASE_URL=sqlite:///./db.sqlite3
MEDIA_DIR=./media/products
```

---

## Points techniques importants

### Anonymat livreur
- Le bot ne transmet jamais le `telegram_id`, `username` ou `first_name` Telegram du livreur au client
- Le préfixe `🚴 Livreur :` est générique
- `copy_message` (pas `forward`) pour ne pas exposer l'expéditeur original

### Mini App → Bot
- La Mini App appelle `Telegram.WebApp.sendData(JSON.stringify(cart))` au moment de "Commander"
- Le bot reçoit cet événement via le handler `web_app_data` et pré-charge le panier dans la FSM

### Webhook vs Polling
- En production : **webhook** (Nginx → FastAPI → python-telegram-bot)
- En dev local : polling (plus simple, pas besoin de HTTPS)

### Mise à jour du message groupe
- Utiliser `edit_message_text` + `edit_message_reply_markup` pour mettre à jour le message après acceptation

---

## Ce qui est hors scope (v1)

- Système de notation / avis
- Notifications push hors Telegram
- Multi-langues
- Zones de livraison / calcul de frais de livraison
- Détail des articles dans l'historique client
- Export CSV des commandes
