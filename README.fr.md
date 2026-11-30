![OVIA Audit Factory](docs/banner.svg)

# OVIA Audit Factory

Le moteur de vente et les générateurs de campagnes derrière les offres d'opérations IA gérées d'OVIA. Trois outils fonctionnels, une seule règle : **tout est un brouillon préparé, un humain approuve avant tout envoi.**

## OVIA Inc Studio Lab

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des technologies qui répondent, apprennent, créent, immergent, protègent et durent, le tout géré de bout en bout.

Ce dépôt est l'atelier derrière ce travail : le moteur d'évaluation qui lit le site web d'une entreprise comme le ferait un client, les campagnes de relance et de chasse qui suivent les devis non signés et les documents manquants, et les paquets qui transforment les constats en première conversation. Chaque production est un brouillon préparé. Rien n'est envoyé avant l'approbation d'un humain, et rien dans un brouillon n'invente ce qu'un site web ne peut pas prouver.

Éditions : [English](README.md) · Français (ce fichier) · [Español](README.es.md)

## 1. Moteur d'évaluation de sites web

Donnez-lui un nom d'entreprise et un site web ; il exécute 21 vérifications portant sur l'accessibilité, la joignabilité, la réservation et la confiance, note le site sur 100 et produit une évaluation d'une page (Markdown / HTML / PDF / JSON) avec les corrections principales en premier. Ce qu'un site web ne peut pas prouver, un téléphone sans réponse, les réponses aux avis, est rapporté comme **Non vérifié**, jamais inventé.

```bash
python -m audit_factory "Example Dental" https://example.com --out audits/
python -m audit_factory --csv prospects.csv --out audits/   # batch
```

## 2. Sauvetage des devis expirants

Travaille les devis non signés d'un entrepreneur par ordre d'ancienneté. Un CSV de devis en entrée, une campagne de suivi préparée en sortie : quatre étapes (prise de contact douce, rappel de valeur, avertissement d'expiration, dernier appel), chacune rédigée dans la langue du client, EN / FR / ES.

```bash
python generate_rescue.py quotes.csv campaign.md
```

## 3. Chasse aux Pièces, la chasse aux documents

Conçue pour les cabinets comptables en saison des impôts : les dossiers clients auxquels il manque encore des feuillets, des reçus et des formulaires, relancés par étapes selon les jours restants avant l'échéance (liste anticipée → doux → pressant → urgent → dernier appel → en retard), chaque brouillon nommant les pièces manquantes exactes, en EN / FR / ES. Les dossiers complets sont ignorés automatiquement.

```bash
python generate_pieces.py clients.csv campaign.md
```

## 4. Baromètre Territorial, le benchmark territorial

Une campagne territoriale pour une autorité régionale, une chambre de commerce ou un organisme de développement économique : un registre d'entreprises locales avec étiquettes de secteur et de municipalité, chacune évaluée, comparées dans une matrice secteur × municipalité, et livrées sous forme de rapport prêt pour un conseil, avec un suivi de cohorte de rattrapage. Les scripts d'appels mystères pour la campagne sont livrés avec.

```bash
python generate_territory.py roster.csv audits/ "Territory name" out/
```

## 5. Paquets de prospection

Pour chaque entreprise évaluée, un paquet : le canal qui la joint réellement (courriel, formulaire ou script téléphonique), le brouillon exact, et les constats sur lesquels il repose. Les brouillons ne portent aucun prix public et se ferment par « Got questions? ».

## 6. Paquets d'agents installables (examples/)

Des installations par configuration seulement pour le réceptionniste IA d'OVIA, chaque fichier étant la configuration complète d'une entreprise fictive, prête à adapter :

- `funeral_switchboard.yaml`: réponse après les heures pour les maisons funéraires
- `registration_desk.yaml`: réservations et listes d'attente pour les camps et les écoles de ski
- `sinistre_first_response.yaml`: ligne de première réponse 24/7 pour les entreprises de restauration après dégâts d'eau ou d'incendie : prise en charge horodatée, photos demandées pendant l'appel, équipe de garde dépêchée, dossier prêt pour l'assureur

## Tests

```bash
python -m pytest tests/ -q   # 19 passed
```

## Licence

Apache-2.0. Construit et exploité par OVIA Inc Studio Lab.
