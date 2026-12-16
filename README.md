# Relance Mails

Outil de suivi et de génération de relances par mail pour les chantiers paysage et VRD, par Oscar Assouly.

## Principe

Un moteur commun, des profils métier interchangeables. Les phases de mission sont les mêmes en paysage et en VRD : **AVP, PRO, VISA, DET, AOR**. Seuls les libellés de lots, les intervenants types et les modèles de mails changent selon le profil (paysage, VRD / data center). Un nouveau contexte = un nouveau profil, sans toucher au moteur.

## Règles de relance (validées le 2026-12-16)

- **Deux relances maximum**, jamais plus. La relance n'est jamais le premier mail : elle suppose une demande initiale déjà envoyée.
- **Relance 1, courtoise** : rappel de la demande initiale, récapitulatif de ce qui a été envoyé et de ce qui est attendu.
- **Relance 2, deuxième et dernière relance, allégée** : simple constat sans retour, demande de revenir dans les plus brefs délais. Pas de mention du planning ni d'appel du directeur dans le mail.
- **Après deux relances sans réponse** : arrêt automatique de la séquence et vérification humaine. Le code doit contrôler si le destinataire a répondu, y compris les réponses automatiques d'absence, avant toute nouvelle action.
- **Jamais d'envoi automatique** : l'outil génère des brouillons, relus et envoyés par l'utilisateur.

## Structure du dépôt

- `frontend/` : tableau de suivi des relances, génération des brouillons.
- `backend/` : logique de séquence, contrôle des réponses, profils métier.
- `modeles/` : les deux tonalités de mail, avec variables.
- `exemples/` : exemples anonymisés uniquement.

## Statut

Spécification et modèles de mails validés le 2026-12-16. Code à construire : tableau de suivi, génération de brouillons, détection des réponses et réponses automatiques.

## Règles

- Aucune donnée client réelle dans ce dépôt public : exemples anonymisés ou fictifs uniquement.
- Aucune clé API dans le code : variables d'environnement uniquement.
- Relecture humaine systématique avant envoi.

## Veille de la boîte mail et anticipation des envois

- Veille constante de la boîte mail pour détecter les réponses aux demandes et relances en cours.
- Détection des réponses automatiques d'absence (« actuellement en congé, je prendrai connaissance de votre message à mon retour le… ») et extraction de la date de retour annoncée.
- La relance suivante est automatiquement reprogrammée en tenant compte de cette date de retour : si aucun retour n'arrive dans les trois jours suivant le retour annoncé, la relance se déclenche à ce moment-là, pas avant.
- Une vraie réponse du destinataire arrête la séquence immédiatement.

## Tableau récapitulatif et validation par les administrateurs

- Un tableau récapitulatif type Google Sheets suit chaque relance : projet, phase, destinataire, demande, dates d'envoi, nombre de relances, réponses reçues, prochaine échéance, statut.
- Les administrateurs du projet (les personnes créées sur le projet, par exemple deux) reçoivent un mail récapitulatif à chaque étape : relance envoyée, réponse reçue, relance à venir.
- Avant chaque envoi programmé, un mail d'anticipation prévient les administrateurs, par exemple : « Nous avons reçu un mail. Une relance est prévue demain à 10 heures. » En cas de doute, l'administrateur relit, personnalise ou modifie avant l'envoi.
- Les relances ne partent donc jamais sans possibilité de contrôle humain préalable.

## Boîtes mail compatibles et activation

L'outil se connecte au fournisseur de messagerie, pas au logiciel de lecture :

- **Gmail / Google Workspace** : connexion par autorisation Google (OAuth), lecture des réponses, création de brouillons, envoi après validation.
- **Outlook / Microsoft 365** : connexion par autorisation Microsoft (OAuth), mêmes fonctions. C'est le cas le plus fréquent en bureau d'études et en entreprise.
- **Apple Mail** : c'est un logiciel de lecture, pas un fournisseur. Si la boîte derrière est iCloud, Gmail ou Microsoft 365, l'outil se connecte à ce fournisseur ; Apple Mail continue d'afficher les mails normalement. iCloud seul est le cas le plus limité (pas d'API riche, accès IMAP avec mot de passe d'application).
- **Autres fournisseurs** : accès IMAP générique possible, plus limité, à traiter au cas par cas.

Activation par l'utilisateur : ouvrir l'outil, choisir son fournisseur, autoriser l'accès sur la page officielle Google ou Microsoft, choisir les administrateurs du projet. Aucun mot de passe n'est saisi dans l'outil ni stocké dans le code.

## Agenda

Coordination avec l'agenda utile mais optionnelle :
- Google Agenda ou Outlook Calendar, selon le fournisseur choisi.
- Usages : échéances de relance visibles dans l'agenda, date de prochaine réunion issue du compte rendu, blocage des envois les jours fériés et pendant les congés de l'expéditeur.
- Sans agenda, l'outil fonctionne avec ses propres dates dans le tableau de suivi.

## Quantification

- Mise en place pour un utilisateur : quelques minutes d'autorisation, aucun coût si les quotas gratuits des API Google/Microsoft suffisent.
- Développement restant : tableau de suivi, génération de brouillons, veille boîte mail et détection des réponses automatiques, notifications administrateurs, connexion agenda optionnelle.

## Synchronisation agenda des envois programmés

- À l'installation, l'outil demande l'autorisation de synchronisation avec l'agenda de l'utilisateur (Google Agenda ou Outlook Calendar, selon le fournisseur).
- Chaque envoi et chaque relance programmés créent automatiquement un événement dans l'agenda : projet, phase, destinataire, type de relance, jour et heure d'envoi prévus. L'utilisateur voit donc dans son agenda quand ça part et à quelle heure.
- Toute modification se répercute : reprogrammation après réponse automatique d'absence (retour + 3 jours), annulation si le destinataire répond, déplacement manuel par l'administrateur. L'événement d'agenda est mis à jour ou supprimé en conséquence, jamais de doublon.
- Un agenda dédié « Relances » est recommandé, pour afficher ou masquer ces événements sans polluer l'agenda principal.

## Personnalisation dès le départ

- Page de configuration à l'installation : fournisseur de messagerie, administrateurs, jours et heures sans envoi, signature.
- Modèles de mails personnalisables par client : phases, dates, noms de clients et de projets, intervenants et destinataires précis, le tout en variables remplies automatiquement depuis le tableau de suivi.
- Chaque client ou contexte peut avoir ses modèles types, anticipés une fois, réutilisés ensuite sans réécriture.

## Notification automatique à l'expéditeur

- Avant chaque envoi, un mail automatique arrive dans la boîte de l'expéditeur et des administrateurs : « Le mail de relance est prévu à telle date, à telle heure, pour tel destinataire. »
- Depuis cette notification, l'expéditeur peut relire le brouillon, le modifier, le reporter ou l'annuler avant l'envoi.

## Garde-fous avant et après envoi

- **Mention dans le mail envoyé** : chaque relance précise qu'il s'agit d'un mail automatique, et que si le destinataire n'est pas le bon, merci de revenir vers les personnes désignées (expéditeur et administrateurs).
- **Contrôle avant envoi** : si une information manque ou semble douteuse (phase absente, date incohérente, destinataire incertain, variable non remplie), le mail ne part pas. Un mail d'alerte est envoyé à l'expéditeur en précisant le problème potentiel à corriger.
- **Pièces jointes** : possibilité de préciser si des pièces jointes sont attendues ou ont été reçues, même sans réponse écrite, et de les signaler dans le tableau de suivi.
- **Réponse d'un tiers** : si, dans la même conversation, c'est un autre intervenant qui répond, une personne absente de la liste des échanges (assistant, collègue, remplaçant), l'outil le détecte et prévient l'expéditeur : mail bien reçu, à vérifier par un humain pour confirmer que c'est bien la réponse attendue, avant d'arrêter la séquence.

## Vérification et tests

- Tests automatisés sur des cas simulés, sans vrais mails : informations contradictoires ou manquantes (phase absente, date incohérente) qui doivent bloquer l'envoi et déclencher l'alerte ; réponse automatique d'absence qui doit reprogrammer à retour + 3 jours ; réponse d'un intervenant tiers qui doit alerter sans arrêter la séquence ; vraie réponse qui doit tout arrêter.
- Test de bout en bout sur une boîte mail de test dédiée, jamais sur des destinataires réels.
- Chaque règle de cette spécification correspond à au moins un test.

## Hébergement

- Le dépôt GitHub héberge le code : les gens peuvent le consulter, le mettre en favori, le copier et l'installer chez eux. Aucun site internet n'est nécessaire pour ça.
- Pour faire tourner l'outil (veille de la boîte mail, envois programmés, notifications), il faut un hébergement qui exécute le backend en continu, par exemple Vercel pour le frontend et un service backend type Render, comme StockPredi et MOE Copilot. Chaque utilisateur héberge sa propre instance avec ses propres autorisations.
