# TASKS.md — Ordre de développement

## Phase 0 — Setup
- [ ] Créer le projet, installer les dépendances (`requirements.txt`)
- [ ] Configurer `.env` avec les vraies valeurs
- [ ] Créer la base de données SQLite + toutes les tables
- [ ] Vérifier que le bot répond à `/start`

## Phase 1 — API produits (FastAPI)
- [ ] Modèles SQLAlchemy (`Product`, `ProductOption`, `Order`, `OrderItem`, `TeamMember`)
- [ ] Route `GET /products` — liste des produits publiés (avec leurs options)
- [ ] Route `GET /products/{id}` — détail d'un produit + options
- [ ] Route `POST /products` — créer un produit + ses options (admin)
- [ ] Route `PUT /products/{id}` — modifier un produit + options (admin)
- [ ] Route `DELETE /products/{id}` — supprimer (admin)
- [ ] Route `POST /products/{id}/publish` — toggle publication
- [ ] Route `POST /products/{id}/soldout` — toggle sold out
- [ ] Upload photo produit (stockage local)
- [ ] ✅ TEST : appels API via curl ou HTTP client

## Phase 2 — Mini App (interface client)
- [ ] Page catalogue (`index.html`) — fetch et affichage des produits, badge SOLD OUT
- [ ] Page fiche produit (`product.html`) — détail, boutons d'options de quantité, prix dynamique
- [ ] Logique panier (JS) — ajout par option, modification, suppression, total
- [ ] Page panier (`cart.html`) — affichage avec option choisie par ligne
- [ ] Blocage ajout au panier si produit sold out
- [ ] Intégration `Telegram.WebApp.sendData()` sur bouton Commander
- [ ] ✅ TEST : Mini App ouvrable depuis Telegram, données envoyées correctement

## Phase 3 — FSM commande client (bot)
- [ ] États FSM définis dans `states.py`
- [ ] Handler `web_app_data` — réception du panier depuis la Mini App
- [ ] État PANIER — récap + bouton confirmer
- [ ] État ASK_ADDRESS — saisie de l'adresse
- [ ] État CONFIRM — récap final + boutons
- [ ] Création de la commande en BDD (statut PENDING)
- [ ] Envoi du message récap dans le groupe équipe avec boutons
- [ ] État WAITING_ACCEPTANCE — message d'attente au client
- [ ] ✅ TEST : flow complet jusqu'à l'envoi groupe

## Phase 4 — Actions équipe (groupe)
- [ ] Handler callback `accept_order` — livreur clique Accepter
  - [ ] Mise à jour message groupe (`✅ Pris par X`)
  - [ ] BDD → statut ACCEPTED + livreur_id
  - [ ] Notification client (état ACTIVE)
  - [ ] Envoi bouton "📦 Marquer comme livré" au livreur
- [ ] Handler callback `refuse_order` — livreur clique Refuser
  - [ ] Log discret, boutons restent pour les autres
- [ ] ✅ TEST : acceptation, refus, mise à jour message groupe

## Phase 5 — Bridge anonyme
- [ ] Détection messages entrants : est-ce un client avec commande ACTIVE ? un livreur ?
- [ ] Relais texte client → livreur (préfixe `📦 Client :`)
- [ ] Relais texte livreur → client (préfixe `🚴 Livreur :`)
- [ ] Relais photos dans les deux sens
- [ ] Bouton annulation côté client + confirmation
- [ ] Handler "Marquer comme livré" côté livreur
  - [ ] BDD → statut DELIVERED
  - [ ] Notification client
  - [ ] Fermeture du bridge
- [ ] ✅ TEST : conversation complète, photos, anonymat vérifié

## Phase 6 — Interface admin
- [ ] Page admin (`admin.html`) — liste des produits avec statuts (publié / brouillon / sold out)
- [ ] Formulaire création/édition produit avec lignes d'options dynamiques (label + prix)
- [ ] Upload photo depuis le formulaire
- [ ] Toggle publication + toggle sold out (indépendants)
- [ ] Commande bot `/admin` réservée aux admins (whitelist)
- [ ] ✅ TEST : créer un produit avec options, sold out visible dans la Mini App

## Phase 6b — Historique des commandes
- [ ] Commande `/historique` côté client → compteurs DELIVERED / CANCELLED
- [ ] Commande `/stats` dans le groupe (admins) → compteurs globaux
- [ ] ✅ TEST : stats cohérentes avec les commandes en BDD

## Phase 7 — Déploiement
- [ ] Config Nginx (reverse proxy + HTTPS via Let's Encrypt)
- [ ] Passer le bot en mode webhook (remplacer polling)
- [ ] Systemd service pour le bot + l'API
- [ ] ✅ TEST : test end-to-end complet en production
