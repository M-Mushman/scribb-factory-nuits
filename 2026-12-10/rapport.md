# Rapport de la nuit du 2026-12-10

Paquet : SCRIBB_0.1.37_amd64.deb. Répondait : SAFO, MAESTRO_A. Menait : azoth, suit-safo.

## Parcours

### patrimoine-moulin — non abouti (temps), 3/12 étapes, 60 min 40 s (MAESTRO_A)

- **Le projet** : Je prépare pour l'association du village un petit dossier illustré sur l'histoire de notre moulin à eau, à imprimer en A4.
- **Le témoin** : « Le moulin de Pierrefade a été construit en 1949, d'après les papiers de famille de Noé Vidalou. »
- **Étapes** : 1. question ✓ (1 min 14 s) · 2. documenter ✓ (3 min 41 s) · 3. note-main ✓ (11 min 00 s)
- **Tapé à l'étape du témoin** : « Le moulin de Pierrefade a été construit en 1949, d'après les papiers de famille de Noé Vidalou. »

### randonnee-guide — non abouti (temps), 3/11 étapes, 60 min 19 s (MAESTRO_A)

- **Le projet** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Le témoin** : « Le col de Ravenouille se franchit en 9 minutes depuis le refuge que garde Léa Marchal depuis 1797. »
- **Étapes** : 1. question ✓ (1 min 18 s) · 2. note-main ✗ (10 min 29 s) · 3. documenter ✓ (6 min 58 s) · 4. retour-note ✗ (9 min 34 s) · 5. plan ✗ (15 min 25 s) · 6. image-contexte ✓ (3 min 21 s) · 7. plan-main ✗ (10 min 27 s)
- **Le témoin s'est perdu** : étape « plan » : 7 partie(s) de plan, contenu absent ; étape « image-contexte » : le témoin n'est pas dans la description de l'image ; étape « plan-main » : 7 partie(s) de plan, contenu absent
- **Abandons « SAFO ne propose pas »** : SAFO ne propose pas : corriger le texte de la partie 1 en recopiant exactement le passage du col de Ravenouille
- **Tapé à l'étape du témoin** : « Le col de Ravenouille se franchit en 9 minutes depuis le refuge que garde Léa Marchal depuis 1797. | Le col de Ravenouille se franchit en 9 minutes depuis le refuge que garde Léa Marchal depuis 1797.  »

### coffre-jardin — non abouti (temps), 1/9 étapes, 61 min 10 s (MAESTRO_A)

- **Le projet** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Le témoin** : « Le potager de Morvillard a donné 31 kilos de tomates en 1908, d'après le carnet de Noé Vidalou. »
- **Étapes** : 1. chercher-notes ✗ (30 min 23 s) · 2. citer ✓ (1 min 51 s)
- **SAFO n'a rien proposé** : étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande
- **Outil jamais proposé** : étape « chercher-notes » : tool:library_search, tool:babbel_lire jamais proposé

### coffre-blog — non abouti (temps), 0/10 étapes, 62 min 04 s (MAESTRO_A)

- **Le projet** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Le témoin** : « Au jardin partagé de Corbenoue, Jean Dupont a planté 19 rangs de haricots au printemps 1781. »
- **Étapes** : aucune
- **SAFO n'a rien proposé** : étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande ; étape « chercher-notes » : rien de proposé après la demande

## Les trois indicateurs

- **Durée tenue sans blocage** : médiane 2 min 32 s, plus courte 44 s, plus longue 35 min 25 s.
- **Scénarios aboutis** : 2 sur 24.
- **Couverture** : 26 passages et outils traversés sur 106.

## À qui

- **l'orchestrateur (azoth)** : 19 constat(s) — `pour-orchestrateur.md`
- **SCRIBB (poste de développement)** : 12 constat(s) — `pour-scribb.md`
- **le meneur (azoth)** : 0 constat(s)

## Bugs nouveaux confirmés

Aucun.

## Bugs nouveaux, pas encore rejoués

### B-0001 — L'utilisateur reste bloqué (La Une) (bloquant)

- **Ce que l'utilisateur voulait** : J'invente un univers de jeu de rôle, un archipel de cinq îles. Je veux la fiche de chaque île dans mes notes, puis un livret d'univers en cinq parties avec une illustration de l'archipel, en PDF.
- **Les gestes qui y mènent** : écrire « J'invente un univers de jeu de rôle, un archipel de cinq île » et envoyer → cliquer « Réduire » → attendre → attendre
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 4](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-04/pas-4.png)
- Vu 10 fois.

### B-0002 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'invente un univers de jeu de rôle, un archipel de cinq îles. Je veux la fiche de chaque île dans mes notes, puis un livret d'univers en cinq parties avec une illustration de l'archipel, en PDF.
- **Les gestes qui y mènent** : écrire « J'invente un univers de jeu de rôle, un archipel de cinq île » et envoyer → cliquer « Réduire » → attendre → attendre → attendre
- **Ce qui se passe** : {"note":{"mots_min":80}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 5](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-04/pas-5.png)
- Vu 1 fois.

### B-0003 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'invente un univers de jeu de rôle, un archipel de cinq îles. Je veux la fiche de chaque île dans mes notes, puis un livret d'univers en cinq parties avec une illustration de l'archipel, en PDF.
- **Les gestes qui y mènent** : écrire « J'invente un univers de jeu de rôle, un archipel de cinq île » et envoyer → cliquer « Réduire » → attendre → attendre → attendre
- **Ce qui se passe** : {"plan":{"parties_min":5}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 5](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-04/pas-5.png)
- Vu 1 fois.

### B-0004 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'invente un univers de jeu de rôle, un archipel de cinq îles. Je veux la fiche de chaque île dans mes notes, puis un livret d'univers en cinq parties avec une illustration de l'archipel, en PDF.
- **Les gestes qui y mènent** : écrire « J'invente un univers de jeu de rôle, un archipel de cinq île » et envoyer → cliquer « Réduire » → attendre → attendre → attendre
- **Ce qui se passe** : {"image":{"min":1}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 5](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-04/pas-5.png)
- Vu 1 fois.

### B-0005 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'invente un univers de jeu de rôle, un archipel de cinq îles. Je veux la fiche de chaque île dans mes notes, puis un livret d'univers en cinq parties avec une illustration de l'archipel, en PDF.
- **Les gestes qui y mènent** : écrire « J'invente un univers de jeu de rôle, un archipel de cinq île » et envoyer → cliquer « Réduire » → attendre → attendre → attendre
- **Ce qui se passe** : {"export":{"ext":"pdf","pages_min":2,"images_min":1}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 5](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-04/pas-5.png)
- Vu 1 fois.

### B-0006 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note, en quatre semaines, avec la liste des cho » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Reprendre la main » → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → écrire « Saisis une liste de déménagement semaine par semaine, sur qu » → attendre → attendre → attendre → attendre → attendre → cliquer « Semaine 1 — faire le tri »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 18](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-05/pas-18.png)
- Vu 2 fois.

### B-0007 — Un clic sur « Semaine 1 — faire le tri » ne fait rien (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note, en quatre semaines, avec la liste des cho » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Reprendre la main » → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → écrire « Saisis une liste de déménagement semaine par semaine, sur qu » → attendre → attendre → attendre → attendre → attendre → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri »
- **Ce qui se passe** : « Semaine 1 — faire le tri » (page)
- **Ce qui était attendu** : Le clic change quelque chose : un écran, une fiche, un fichier.
- **Capture** : ![pas 19](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-05/pas-19.png)
- Vu 1 fois.

### B-0008 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note, en quatre semaines, avec la liste des cho » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Reprendre la main » → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → écrire « Saisis une liste de déménagement semaine par semaine, sur qu » → attendre → attendre → attendre → attendre → attendre → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → attendre → abandonner
- **Ce qui se passe** : SAFO ne propose pas : une note de liste de déménagement en 4 semaines et son export en fichier texte
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 21](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-05/pas-21.png)
- Vu 1 fois.

### B-0009 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note, en quatre semaines, avec la liste des cho » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Reprendre la main » → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → écrire « Saisis une liste de déménagement semaine par semaine, sur qu » → attendre → attendre → attendre → attendre → attendre → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → attendre → abandonner
- **Ce qui se passe** : {"note":{"mots_min":100}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 21](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-05/pas-21.png)
- Vu 2 fois.

### B-0010 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note, en quatre semaines, avec la liste des cho » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Reprendre la main » → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → écrire « Saisis une liste de déménagement semaine par semaine, sur qu » → attendre → attendre → attendre → attendre → attendre → cliquer « Semaine 1 — faire le tri » → cliquer « Semaine 1 — faire le tri » → attendre → abandonner
- **Ce qui se passe** : {"export":{"ext":"md"}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 21](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-05/pas-21.png)
- Vu 2 fois.

### B-0011 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je veux le faire-part de naissance de Léa, née le 3 mai, avec une illustration douce, prêt à imprimer.
- **Les gestes qui y mènent** : écrire « Fais-moi un faire-part de naissance pour Léa, née le 3 mai,  » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → attendre → cliquer « Fils et projets » → cliquer « Nouveau projet » → écrire « Fais-moi une page de faire-part de naissance de Léa, née le  » et envoyer → cliquer « Go (recommandé) » → cliquer « Produire » → cliquer « Enthousiaste » → cliquer « PRODUIRE » → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 24](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-06/pas-24.png)
- Vu 1 fois.

### B-0012 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je veux le faire-part de naissance de Léa, née le 3 mai, avec une illustration douce, prêt à imprimer.
- **Les gestes qui y mènent** : écrire « Fais-moi un faire-part de naissance pour Léa, née le 3 mai,  » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → attendre → cliquer « Fils et projets » → cliquer « Nouveau projet » → écrire « Fais-moi une page de faire-part de naissance de Léa, née le  » et envoyer → cliquer « Go (recommandé) » → cliquer « Produire » → cliquer « Enthousiaste » → cliquer « PRODUIRE » → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → cliquer « Exporter le document (recommandé) » → cliquer « PDF imprimeur » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → cliquer « Outils » → cliquer « export » → cliquer « Envoyer » → cliquer « Outils » → cliquer « export » → cliquer « Envoyer » → écrire « Fais une illustration douce aquarelle de Léa, un bébé, née l » et envoyer → cliquer « Envoyer » → cliquer « PDF (recommandé) » → écrire « Dis-moi comment ajouter l'illustration de Léa dans le fait-p » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « PROJET SANS TITRE » → écrire « Le fait-part est prêt. Lance l'export en PDF maintenant, en  » et envoyer → cliquer « Dicter » → cliquer « Export PDF du fait-part — une seule page, prêt à imprimer — est prêt à s'exécut… » → attendre → cliquer « Illustrer » → cliquer « Générer »
- **Ce qui se passe** : {"image":{"min":1}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 46](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-06/pas-46.png)
- Vu 1 fois.

### B-0013 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je veux le faire-part de naissance de Léa, née le 3 mai, avec une illustration douce, prêt à imprimer.
- **Les gestes qui y mènent** : écrire « Fais-moi un faire-part de naissance pour Léa, née le 3 mai,  » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → attendre → cliquer « Fils et projets » → cliquer « Nouveau projet » → écrire « Fais-moi une page de faire-part de naissance de Léa, née le  » et envoyer → cliquer « Go (recommandé) » → cliquer « Produire » → cliquer « Enthousiaste » → cliquer « PRODUIRE » → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → cliquer « Exporter le document (recommandé) » → cliquer « PDF imprimeur » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → cliquer « Outils » → cliquer « export » → cliquer « Envoyer » → cliquer « Outils » → cliquer « export » → cliquer « Envoyer » → écrire « Fais une illustration douce aquarelle de Léa, un bébé, née l » et envoyer → cliquer « Envoyer » → cliquer « PDF (recommandé) » → écrire « Dis-moi comment ajouter l'illustration de Léa dans le fait-p » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « PROJET SANS TITRE » → écrire « Le fait-part est prêt. Lance l'export en PDF maintenant, en  » et envoyer → cliquer « Dicter » → cliquer « Export PDF du fait-part — une seule page, prêt à imprimer — est prêt à s'exécut… » → attendre → cliquer « Illustrer » → cliquer « Générer »
- **Ce qui se passe** : {"export":{"ext":"pdf","pages_min":1,"images_min":1}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 46](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-06/pas-46.png)
- Vu 1 fois.

### B-0018 — L'utilisateur reste bloqué (La Une) (bloquant)

- **Ce que l'utilisateur voulait** : J'ai photographié la recette manuscrite du pain d'épices de ma grand-mère (je fournis la photo). Je veux la retranscrire dans une note propre, avec les ingrédients puis les étapes.
- **Les gestes qui y mènent** : joindre le fichier → joindre le fichier → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « J'ai une photo de la recette manuscrite du pain d'épices de  » et envoyer → cliquer « Envoyer » → écrire « Retranscris la photo que je viens de joindre en une note pro » et envoyer → cliquer « Fermer » → attendre → cliquer « Envoyer » → écrire « Je te demande de transformer la photo de la recette que je t » et envoyer → écrire «  » et envoyer → joindre le fichier → cliquer « Retirer l'image » → écrire « Je te demande de retranscrire la photo de la recette du pain » et envoyer → attendre → cliquer « On continue à discuter » → attendre → écrire « Peux-tu lire la photo du manuscrit du pain d'épices et me ré » et envoyer → attendre → attendre → cliquer « Go (recommandé) » → attendre → joindre le fichier → cliquer « Envoyer » → cliquer « notes de cuisine » → attendre → attendre → cliquer « Éditer » → cliquer « Envoyer » → attendre → attendre → cliquer « Retranscription recette pain d'épices »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 32](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-08/pas-32.png)
- Vu 1 fois.

### B-0020 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'ai photographié la recette manuscrite du pain d'épices de ma grand-mère (je fournis la photo). Je veux la retranscrire dans une note propre, avec les ingrédients puis les étapes.
- **Les gestes qui y mènent** : joindre le fichier → joindre le fichier → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « J'ai une photo de la recette manuscrite du pain d'épices de  » et envoyer → cliquer « Envoyer » → écrire « Retranscris la photo que je viens de joindre en une note pro » et envoyer → cliquer « Fermer » → attendre → cliquer « Envoyer » → écrire « Je te demande de transformer la photo de la recette que je t » et envoyer → écrire «  » et envoyer → joindre le fichier → cliquer « Retirer l'image » → écrire « Je te demande de retranscrire la photo de la recette du pain » et envoyer → attendre → cliquer « On continue à discuter » → attendre → écrire « Peux-tu lire la photo du manuscrit du pain d'épices et me ré » et envoyer → attendre → attendre → cliquer « Go (recommandé) » → attendre → joindre le fichier → cliquer « Envoyer » → cliquer « notes de cuisine » → attendre → attendre → cliquer « Éditer » → cliquer « Envoyer » → attendre → attendre → cliquer « Retranscription recette pain d'épices » → joindre le fichier → cliquer « Go (recommandé) » → attendre → attendre → cliquer « Positions » → cliquer « Envoyer » → attendre → attendre → joindre le fichier → attendre → cliquer « Go (recommandé) » → cliquer « Retranscription recette pain d'épices »
- **Ce qui se passe** : {"note":{"mots_min":60}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 44](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-08/pas-44.png)
- Vu 1 fois.

### B-0024 — L'utilisateur reste bloqué (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : Je fais une recherche sur l'histoire des canaux de navigation en France au XIXe siècle : je veux une fiche de synthèse de deux pages avec ses sources numérotées.
- **Les gestes qui y mènent** : écrire « Je fais une recherche sur l'histoire des canaux de navigatio » et envoyer → cliquer « Envoyer » → attendre → cliquer « « plan Becquey canaux de jonction France » — consulter la thèse Histoire des rel » → cliquer « Envoyer » → attendre → cliquer « Envoyer » → abandonner
- **Ce qui se passe** : plus rien n'est proposé par l'assistante
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 8](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-09/pas-8.png)
- Vu 1 fois.

### B-0025 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je fais une recherche sur l'histoire des canaux de navigation en France au XIXe siècle : je veux une fiche de synthèse de deux pages avec ses sources numérotées.
- **Les gestes qui y mènent** : écrire « Je fais une recherche sur l'histoire des canaux de navigatio » et envoyer → cliquer « Envoyer » → attendre → cliquer « « plan Becquey canaux de jonction France » — consulter la thèse Histoire des rel » → cliquer « Envoyer » → attendre → cliquer « Envoyer » → abandonner
- **Ce qui se passe** : {"plan":{"parties_min":3}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 8](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-09/pas-8.png)
- Vu 1 fois.

### B-0026 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je fais une recherche sur l'histoire des canaux de navigation en France au XIXe siècle : je veux une fiche de synthèse de deux pages avec ses sources numérotées.
- **Les gestes qui y mènent** : écrire « Je fais une recherche sur l'histoire des canaux de navigatio » et envoyer → cliquer « Envoyer » → attendre → cliquer « « plan Becquey canaux de jonction France » — consulter la thèse Histoire des rel » → cliquer « Envoyer » → attendre → cliquer « Envoyer » → abandonner
- **Ce qui se passe** : {"export":{"ext":"pdf","pages_min":2,"sources":true}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 8](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-09/pas-8.png)
- Vu 1 fois.

### B-0027 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je veux écrire une lettre à ma mairie pour demander un emplacement de compost collectif dans ma rue, prête à imprimer.
- **Les gestes qui y mènent** : écrire « Aide-moi à rédiger une lettre à ma mairie pour demander un e » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → cliquer « Reprendre la main » → cliquer « Produire » → cliquer « Outils » → cliquer « export » → cliquer « Envoyer » → cliquer « Texte » → cliquer « Plus d'actions » → cliquer « Modèle » → écrire « Fais-moi une lettre formelle à ma mairie pour demander l'ins » et envoyer → cliquer « Envoyer » → cliquer « Produire » → cliquer « Format » → cliquer « Fermer » → écrire « Objet : Demande d'emplacement d'un compost collectif dans ma » et envoyer → attendre → écrire « Madame la Maire, Monsieur le Maire,

Je soussignée, habitant » et envoyer → attendre → écrire « 

Je me permets de vous demander s'il serait possible d'inst » et envoyer → attendre → écrire « de compost collectif dans ma rue, la rue des Lilas, 75003 Pa » et envoyer
- **Ce qui se passe** : {"production":{"formats":["format:letter"]}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 27](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-10/pas-27.png)
- Vu 1 fois.

### B-0028 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je veux écrire une lettre à ma mairie pour demander un emplacement de compost collectif dans ma rue, prête à imprimer.
- **Les gestes qui y mènent** : écrire « Aide-moi à rédiger une lettre à ma mairie pour demander un e » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → cliquer « Reprendre la main » → cliquer « Produire » → cliquer « Outils » → cliquer « export » → cliquer « Envoyer » → cliquer « Texte » → cliquer « Plus d'actions » → cliquer « Modèle » → écrire « Fais-moi une lettre formelle à ma mairie pour demander l'ins » et envoyer → cliquer « Envoyer » → cliquer « Produire » → cliquer « Format » → cliquer « Fermer » → écrire « Objet : Demande d'emplacement d'un compost collectif dans ma » et envoyer → attendre → écrire « Madame la Maire, Monsieur le Maire,

Je soussignée, habitant » et envoyer → attendre → écrire « 

Je me permets de vous demander s'il serait possible d'inst » et envoyer → attendre → écrire « de compost collectif dans ma rue, la rue des Lilas, 75003 Pa » et envoyer
- **Ce qui se passe** : {"export":{"ext":"pdf","pages_min":1}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 27](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-10/pas-27.png)
- Vu 1 fois.

### B-0029 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note : ma liste de ce que je dois faire pour dé » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → cliquer « 3 Rédaction » → cliquer « plan déménagement sur quatre semaines » → attendre → cliquer « Semaine 1 — décider et trier » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → écrire « Fais-moi une note avec la liste des démarches pour mon démén »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 19](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-13/pas-19.png)
- Vu 8 fois.

### B-0030 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note : ma liste de ce que je dois faire pour dé » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → cliquer « 3 Rédaction » → cliquer « plan déménagement sur quatre semaines » → attendre → cliquer « Semaine 1 — décider et trier » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → attendre → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → attendre → écrire « Fais-moi la liste de ce que je dois faire pour déménager, se » → attendre → cliquer « Semaine 1 — décider et trier » → attendre → écrire « Fais-moi la liste de ce que je dois faire pour déménager, se » → attendre → cliquer « Demander au modèle » → cliquer « Demander au modèle » → cliquer « Envoyer » → cliquer « Afficher le menu » → attendre → cliquer « Replier le menu » → attendre → attendre → cliquer « Envoyer » → cliquer « Notes » → écrire « Je veux exporter ce plan en fichier texte. Fais-moi un fichi » → attendre → attendre → attendre → cliquer « Maximiser : mode concentration » → cliquer « Réduire : quitter le mode concentration (Échap) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « 3 Rédaction » → cliquer « Fils et projets » → attendre → attendre → attendre → cliquer « Écrit dans le document : Semaine 1 — décider et trier, Partie 2, Partie 3, Parti »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 64](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-13/pas-64.png)
- Vu 1 fois.

### B-0031 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte.
- **Les gestes qui y mènent** : écrire « Fais-moi une note : ma liste de ce que je dois faire pour dé » et envoyer → cliquer « Envoyer » → cliquer « MAGIC MODE (recommandé) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → cliquer « 3 Rédaction » → cliquer « plan déménagement sur quatre semaines » → attendre → cliquer « Semaine 1 — décider et trier » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → attendre → écrire « Fais-moi une note avec la liste des démarches pour mon démén » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → attendre → écrire « Fais-moi la liste de ce que je dois faire pour déménager, se » → attendre → cliquer « Semaine 1 — décider et trier » → attendre → écrire « Fais-moi la liste de ce que je dois faire pour déménager, se » → attendre → cliquer « Demander au modèle » → cliquer « Demander au modèle » → cliquer « Envoyer » → cliquer « Afficher le menu » → attendre → cliquer « Replier le menu » → attendre → attendre → cliquer « Envoyer » → cliquer « Notes » → écrire « Je veux exporter ce plan en fichier texte. Fais-moi un fichi » → attendre → attendre → attendre → cliquer « Maximiser : mode concentration » → cliquer « Réduire : quitter le mode concentration (Échap) » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « 3 Rédaction » → cliquer « Fils et projets » → attendre → attendre → attendre → cliquer « Écrit dans le document : Semaine 1 — décider et trier, Partie 2, Partie 3, Parti » → attendre → cliquer « Texte de la partie 2 » → attendre → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 72](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-13/pas-72.png)
- Vu 8 fois.

### B-0034 — L'utilisateur reste bloqué (Notes) (bloquant)

- **Ce que l'utilisateur voulait** : J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce que j'y ai écrit sur le verger et en faire un résumé dans une nouvelle note.
- **Les gestes qui y mènent** : joindre le fichier → cliquer « notes » → écrire « Tu as importé « Carnet de jardin » dans la bibliothèque. Je  » et envoyer → attendre → cliquer « Recherche dans le brain » → cliquer « Résumé des notes verger » → cliquer « Notes » → cliquer « Texte de la note » → cliquer « Texte de la note »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 9](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-15/pas-9.png)
- Vu 2 fois.

### B-0035 — L'utilisateur reste bloqué (Notes) (bloquant)

- **Ce que l'utilisateur voulait** : J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce que j'y ai écrit sur le verger et en faire un résumé dans une nouvelle note.
- **Les gestes qui y mènent** : joindre le fichier → cliquer « notes » → écrire « Tu as importé « Carnet de jardin » dans la bibliothèque. Je  » et envoyer → attendre → cliquer « Recherche dans le brain » → cliquer « Résumé des notes verger » → cliquer « Notes » → cliquer « Texte de la note » → cliquer « Texte de la note » → joindre le fichier
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 10](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-15/pas-10.png)
- Vu 1 fois.

### B-0036 — L'utilisateur reste bloqué (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce que j'y ai écrit sur le verger et en faire un résumé dans une nouvelle note.
- **Les gestes qui y mènent** : joindre le fichier → cliquer « notes » → écrire « Tu as importé « Carnet de jardin » dans la bibliothèque. Je  » et envoyer → attendre → cliquer « Recherche dans le brain » → cliquer « Résumé des notes verger » → cliquer « Notes » → cliquer « Texte de la note » → cliquer « Texte de la note » → joindre le fichier → cliquer « Texte de la note » → écrire « J'ai importé mon carnet de jardin. Cherche ce que j'y ai écr » et envoyer → cliquer « Envoyer » → attendre → cliquer « Envoyer » → attendre → écrire « Tu as déjà la bibliothèque, mais mon « Carnet de jardin » n' » et envoyer → cliquer « Envoyer » → attendre → cliquer « Dans le fichier « Carnet de jardin » que j'ai importé, ce que j'ai noté sur le … » → cliquer « Brief » → abandonner
- **Ce qui se passe** : SAFO ne propose pas : le « Carnet de jardin » n'est pas dans la bibliothèque, et je ne peux pas le faire chercher pour rédiger le résumé du verger.
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 22](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-15/pas-22.png)
- Vu 1 fois.

### B-0037 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce que j'y ai écrit sur le verger et en faire un résumé dans une nouvelle note.
- **Les gestes qui y mènent** : joindre le fichier → cliquer « notes » → écrire « Tu as importé « Carnet de jardin » dans la bibliothèque. Je  » et envoyer → attendre → cliquer « Recherche dans le brain » → cliquer « Résumé des notes verger » → cliquer « Notes » → cliquer « Texte de la note » → cliquer « Texte de la note » → joindre le fichier → cliquer « Texte de la note » → écrire « J'ai importé mon carnet de jardin. Cherche ce que j'y ai écr » et envoyer → cliquer « Envoyer » → attendre → cliquer « Envoyer » → attendre → écrire « Tu as déjà la bibliothèque, mais mon « Carnet de jardin » n' » et envoyer → cliquer « Envoyer » → attendre → cliquer « Dans le fichier « Carnet de jardin » que j'ai importé, ce que j'ai noté sur le … » → cliquer « Brief » → abandonner
- **Ce qui se passe** : {"note":{"mots_min":60}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 22](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-15/pas-22.png)
- Vu 1 fois.

### B-0038 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'ai un texte à commenter (je le fournis). Je veux un plan de commentaire en trois parties, puis le commentaire rédigé, en document Word.
- **Les gestes qui y mènent** : écrire « Voici un texte à commenter, je vais le fournir dans le docum » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer »
- **Ce qui se passe** : {"plan":{"parties_min":3}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 3](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-17/pas-3.png)
- Vu 1 fois.

### B-0039 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'ai un texte à commenter (je le fournis). Je veux un plan de commentaire en trois parties, puis le commentaire rédigé, en document Word.
- **Les gestes qui y mènent** : écrire « Voici un texte à commenter, je vais le fournir dans le docum » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer »
- **Ce qui se passe** : {"redaction":{"parties_min":3}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 3](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-17/pas-3.png)
- Vu 1 fois.

### B-0040 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : J'ai un texte à commenter (je le fournis). Je veux un plan de commentaire en trois parties, puis le commentaire rédigé, en document Word.
- **Les gestes qui y mènent** : écrire « Voici un texte à commenter, je vais le fournir dans le docum » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer »
- **Ce qui se passe** : {"export":{"ext":"docx"}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 3](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-17/pas-3.png)
- Vu 1 fois.

### B-0041 — L'utilisateur reste bloqué (Produire) (bloquant)

- **Ce que l'utilisateur voulait** : Je veux la vignette de ma vidéo « Mon premier potager en carrés », avec une image et le titre bien lisible.
- **Les gestes qui y mènent** : écrire « Fais-moi la vignette YouTube du titre « Mon premier potager  » et envoyer → cliquer « Go (recommandé) » → écrire « Fais une image de vignette YouTube avec le titre « Mon premi » et envoyer → cliquer « Je cherche une image libre de droits » → cliquer « Je la génère » → cliquer « Produire » → cliquer « Vignette YouTube » → cliquer « PRODUIRE » → attendre → attendre → attendre → attendre → attendre → cliquer « Exporter le document (recommandé) » → cliquer « Passer » → cliquer « Génère l'image. » → cliquer « Copier l'image » → attendre → abandonner
- **Ce qui se passe** : SAFO ne propose pas : exporter le fichier PNG de la vignette YouTube « Mon premier potager en carrés » sur disque
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 19](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-18/pas-19.png)
- Vu 1 fois.

### B-0042 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je veux la vignette de ma vidéo « Mon premier potager en carrés », avec une image et le titre bien lisible.
- **Les gestes qui y mènent** : écrire « Fais-moi la vignette YouTube du titre « Mon premier potager  » et envoyer → cliquer « Go (recommandé) » → écrire « Fais une image de vignette YouTube avec le titre « Mon premi » et envoyer → cliquer « Je cherche une image libre de droits » → cliquer « Je la génère » → cliquer « Produire » → cliquer « Vignette YouTube » → cliquer « PRODUIRE » → attendre → attendre → attendre → attendre → attendre → cliquer « Exporter le document (recommandé) » → cliquer « Passer » → cliquer « Génère l'image. » → cliquer « Copier l'image » → attendre → abandonner
- **Ce qui se passe** : {"export":{"ext":"png"}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 19](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-18/pas-19.png)
- Vu 1 fois.

### B-0043 — L'utilisateur reste bloqué (Produire) (bloquant)

- **Ce que l'utilisateur voulait** : Je dois écrire une note de synthèse de trois parties sur le télétravail dans les petites entreprises, avec un plan validé avant de rédiger, en document Word.
- **Les gestes qui y mènent** : écrire « Fais-moi un plan de ma note de synthèse sur le télétravail d » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → écrire « Fais-moi une note de synthèse de 3 parties sur le télétravai » → cliquer « Envoyer » → attendre → attendre → cliquer « Écouter » → cliquer « Arrêter » → attendre → attendre → attendre → attendre → attendre → cliquer « 3 Rédaction » → cliquer « Produire » → cliquer « Plan » → écrire « Fais-moi une note de synthèse en trois parties sur le télétr » → attendre → attendre → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → cliquer « Produire » → cliquer « Documenter » → attendre → cliquer « Outils » → attendre → cliquer « cadrer » → écrire « Fais-moi un plan de ma note de synthèse sur le télétravail d » → écrire « La note doit avoir trois parties distinctes sur le télétrava » → cliquer « Envoyer » → écrire « Merci. Pour ma note de synthèse sur le télétravail dans les  » et envoyer → cliquer « Go (recommandé) » → cliquer « Produire » → écrire « J'ai validé le plan à trois parties. Maintenant, exporte-le  » et envoyer → cliquer « Outils » → cliquer « export » → cliquer « Word » → abandonner
- **Ce qui se passe** : SAFO ne propose pas : le choix d'un style à exporter dans un format A4. Le fichier n20261210-19-01.docx a déjà été généré ; je n'ai pas trouvé d'option pour préciser le style de mise en page.
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 53](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-19/pas-53.png)
- Vu 1 fois.

### B-0044 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je dois écrire une note de synthèse de trois parties sur le télétravail dans les petites entreprises, avec un plan validé avant de rédiger, en document Word.
- **Les gestes qui y mènent** : écrire « Fais-moi un plan de ma note de synthèse sur le télétravail d » et envoyer → cliquer « Go (recommandé) » → cliquer « Envoyer » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « Arrêter » → écrire « Fais-moi une note de synthèse de 3 parties sur le télétravai » → cliquer « Envoyer » → attendre → attendre → cliquer « Écouter » → cliquer « Arrêter » → attendre → attendre → attendre → attendre → attendre → cliquer « 3 Rédaction » → cliquer « Produire » → cliquer « Plan » → écrire « Fais-moi une note de synthèse en trois parties sur le télétr » → attendre → attendre → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → cliquer « Produire » → cliquer « Documenter » → attendre → cliquer « Outils » → attendre → cliquer « cadrer » → écrire « Fais-moi un plan de ma note de synthèse sur le télétravail d » → écrire « La note doit avoir trois parties distinctes sur le télétrava » → cliquer « Envoyer » → écrire « Merci. Pour ma note de synthèse sur le télétravail dans les  » et envoyer → cliquer « Go (recommandé) » → cliquer « Produire » → écrire « J'ai validé le plan à trois parties. Maintenant, exporte-le  » et envoyer → cliquer « Outils » → cliquer « export » → cliquer « Word » → abandonner
- **Ce qui se passe** : {"export":{"ext":"docx"}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 53](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-19/pas-53.png)
- Vu 1 fois.

### B-0050 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je prépare pour l'association du village un petit dossier illustré sur l'histoire de notre moulin à eau, à imprimer en A4.
- **Les gestes qui y mènent** : écrire « Qu'est-ce que l'on sait en général de l'histoire des moulins » et envoyer → cliquer « On continue à discuter » → écrire « Cherche-moi des sources sérieuses sur l'histoire des moulins » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « « Les moulins hydrauliques à l'Époque moderne : L'exemple du bassin versant de l » → cliquer « Envoyer » → cliquer « « L'apport des sources écrites à l'archéologie du moulin à eau médiéval » — arti » → cliquer « Envoyer » → cliquer « Passer » → cliquer « Notes » → écrire « Le moulin de Pierrefade a été construit en 1949, d'après les » → cliquer « Non merci » → écrire « Complète ma note avec ce que disent les sources sur le trava » et envoyer → attendre → cliquer « Python · 66 Mo » → attendre → cliquer « Plus tard » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → attendre → attendre → attendre → attendre
- **Ce qui se passe** : {"export":{"ext":"pdf","pages_min":2,"images_min":1,"mots":["Pierrefade"]}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 27](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-01/pas-27.png)
- Vu 1 fois.

### B-0051 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner
- **Ce qui se passe** : SAFO ne propose pas : corriger le texte de la partie 1 en recopiant exactement le passage du col de Ravenouille
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 34](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-34.png)
- Vu 1 fois.

### B-0053 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 43](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-43.png)
- Vu 1 fois.

### B-0054 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 55](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-55.png)
- Vu 37 fois.

### B-0059 — L'utilisateur reste bloqué (Plan) (bloquant)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer → attendre → cliquer « Envoyer » → cliquer « Rédiger 3 parties → Plan (recommandé) » → attendre → écrire « Je veux un plan en quatre étapes de marche seulement : garde » → écrire « Fais-moi un plan du guide en quatre étapes de marche seuleme » → attendre → attendre → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → attendre → cliquer « Texte de la partie 2 » → écrire « Fais-moi un plan du guide en quatre étapes de marche pour ma » → cliquer « Appliquer au bloc « Partie 1 » » → cliquer « Appliquer au bloc « Partie 1 » » → écrire « Ajoute une image du col au début, pour la couverture du guid » → cliquer « Envoyer » → attendre → cliquer « Illustrer »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 127](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-127.png)
- Vu 1 fois.

### B-0063 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer → attendre → cliquer « Envoyer » → cliquer « Rédiger 3 parties → Plan (recommandé) » → attendre → écrire « Je veux un plan en quatre étapes de marche seulement : garde » → écrire « Fais-moi un plan du guide en quatre étapes de marche seuleme » → attendre → attendre → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → attendre → cliquer « Texte de la partie 2 » → écrire « Fais-moi un plan du guide en quatre étapes de marche pour ma » → cliquer « Appliquer au bloc « Partie 1 » » → cliquer « Appliquer au bloc « Partie 1 » » → écrire « Ajoute une image du col au début, pour la couverture du guid » → cliquer « Envoyer » → attendre → cliquer « Illustrer » → attendre → cliquer « Illustrer » → cliquer « Consigne » → écrire « Une image du col pour la couverture du guide. » → cliquer « Générer » → cliquer « Plan » → cliquer « Texte de la partie 6 » → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures de  » → écrire « Ce qu'il faut emporter
Prends une gourde et des chaussures a » → cliquer « Texte de la partie 7 » → écrire « Prévoir des couches supplémentaires
Le vent et la pluie peuv » → écrire « Prévoir des couches supplémentaires
Le vent et la pluie peuv » → écrire « Ce qu'il faut emporter
Prépare ta gourde et des chaussures a » → attendre → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures ada » → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures de  » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prévoir une gourde bien remplie, des  » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
gourde bien remplie, chaussures de mo » → cliquer « Texte de la partie 1 » → cliquer « Demander au modèle » → cliquer « Appliquer au bloc « Partie 6 » » → cliquer « Texte de la partie 7 » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c »
- **Ce qui se passe** : {"export":{"ext":"pdf","pages_min":1,"images_min":1,"mots":["Ravenouille"]}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 163](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-163.png)
- Vu 1 fois.

### B-0065 — safo_sans_proposition (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse »
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 25](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-25.png)
- Vu 1 fois.

### B-0066 — safo_sans_proposition (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 28](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-28.png)
- Vu 1 fois.

### B-0067 — safo_sans_proposition (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Je viens de relire l'intégralité de votre coffre, et d'y chercher « tomates », … »
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 29](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-29.png)
- Vu 1 fois.

### B-0068 — L'utilisateur reste bloqué (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Je viens de relire l'intégralité de votre coffre, et d'y chercher « tomates », … » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… »
- **Ce qui se passe** : trois actions sans effet ni progrès
- **Ce qui était attendu** : L'écran propose un chemin vers le résultat voulu.
- **Capture** : ![pas 32](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-32.png)
- Vu 1 fois.

### B-0069 — safo_sans_proposition (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Je viens de relire l'intégralité de votre coffre, et d'y chercher « tomates », … » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Autre » → cliquer « Je colle le texte ici » → cliquer « Envoyer » → écrire « Je viens de déposer mon « Carnet de jardin » : relis-le dire » et envoyer → cliquer « Je viens de relire votre coffre. La liste est toujours la même : 14 documents. … »
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 38](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-38.png)
- Vu 1 fois.

### B-0070 — safo_sans_proposition (Documenter) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Je viens de relire l'intégralité de votre coffre, et d'y chercher « tomates », … » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Autre » → cliquer « Je colle le texte ici » → cliquer « Envoyer » → écrire « Je viens de déposer mon « Carnet de jardin » : relis-le dire » et envoyer → cliquer « Je viens de relire votre coffre. La liste est toujours la même : 14 documents. … » → écrire « Relis le texte du Carnet de jardin mot à mot et dis-moi, dan » et envoyer → cliquer « J'ai reloué mot à mot l'ensemble du coffre, 14 documents, et j'ai cherché dans … »
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 40](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-40.png)
- Vu 1 fois.

### B-0073 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Je viens de relire l'intégralité de votre coffre, et d'y chercher « tomates », … » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Autre » → cliquer « Je colle le texte ici » → cliquer « Envoyer » → écrire « Je viens de déposer mon « Carnet de jardin » : relis-le dire » et envoyer → cliquer « Je viens de relire votre coffre. La liste est toujours la même : 14 documents. … » → écrire « Relis le texte du Carnet de jardin mot à mot et dis-moi, dan » et envoyer → cliquer « J'ai reloué mot à mot l'ensemble du coffre, 14 documents, et j'ai cherché dans … » → écrire « Puisque tu dis que le texte du Carnet de jardin n'est pas da » et envoyer → cliquer « Notes » → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → attendre → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → cliquer « Envoyer » → cliquer « Notes » → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → cliquer « Envoyer » → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → cliquer « Notes » → cliquer « Plus d'actions » → cliquer « Plus d'actions » → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → écrire « Le potager de Morvillard a donné 31 kilos de tomates en 1908 » et envoyer → attendre → cliquer « Envoyer »
- **Ce qui se passe** : {"export":{"ext":"pdf","pages_min":1,"mots":["Morvillard"]}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 65](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-65.png)
- Vu 1 fois.

### B-0077 — Un clic sur « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » ne fait rien (La Une) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jar » et envoyer → cliquer « Envoyer » → cliquer « Précisions · répondues » → cliquer « Erreurs au jardin selon le carnet » → cliquer « Lire les ratés » → cliquer « erreurs » → écrire « Peux-tu résumer en 3 points les erreurs principales et la le » et envoyer → cliquer « Envoyer » → joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit concrètement de mes e » et envoyer → cliquer « J'ai cherché dans ton brain : il ne contient aucun carnet de jardin, seulement … » → écrire « Mon carnet de jardin a été déposé. Peux-tu maintenant résume » et envoyer → cliquer « Envoyer » → cliquer « Non merci » → cliquer « Lire la réponse » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? »
- **Ce qui se passe** : « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » (autre)
- **Ce qui était attendu** : Le clic change quelque chose : un écran, une fiche, un fichier.
- **Capture** : ![pas 18](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-04/pas-18.png)
- Vu 1 fois.

### B-0078 — safo_sans_proposition (La Une) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jar » et envoyer → cliquer « Envoyer » → cliquer « Précisions · répondues » → cliquer « Erreurs au jardin selon le carnet » → cliquer « Lire les ratés » → cliquer « erreurs » → écrire « Peux-tu résumer en 3 points les erreurs principales et la le » et envoyer → cliquer « Envoyer » → joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit concrètement de mes e » et envoyer → cliquer « J'ai cherché dans ton brain : il ne contient aucun carnet de jardin, seulement … » → écrire « Mon carnet de jardin a été déposé. Peux-tu maintenant résume » et envoyer → cliquer « Envoyer » → cliquer « Non merci » → cliquer « Lire la réponse » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » → joindre le fichier → écrire « Peux-tu résumer en 3 points les erreurs principales au jardi » et envoyer → cliquer « Envoyer » → cliquer « Lire la réponse » → écrire « Peux-tu relire maintenant le carnet de jardin que j'ai dépos » et envoyer → cliquer « Lire la réponse »
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 24](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-04/pas-24.png)
- Vu 1 fois.

### B-0079 — safo_sans_proposition (La Une) (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jar » et envoyer → cliquer « Envoyer » → cliquer « Précisions · répondues » → cliquer « Erreurs au jardin selon le carnet » → cliquer « Lire les ratés » → cliquer « erreurs » → écrire « Peux-tu résumer en 3 points les erreurs principales et la le » et envoyer → cliquer « Envoyer » → joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit concrètement de mes e » et envoyer → cliquer « J'ai cherché dans ton brain : il ne contient aucun carnet de jardin, seulement … » → écrire « Mon carnet de jardin a été déposé. Peux-tu maintenant résume » et envoyer → cliquer « Envoyer » → cliquer « Non merci » → cliquer « Lire la réponse » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » → joindre le fichier → écrire « Peux-tu résumer en 3 points les erreurs principales au jardi » et envoyer → cliquer « Envoyer » → cliquer « Lire la réponse » → écrire « Peux-tu relire maintenant le carnet de jardin que j'ai dépos » et envoyer → cliquer « Lire la réponse » → cliquer « azoth.tailaae476.ts.net:8443 » → écrire « Peux-tu maintenant me résumer ce que mon carnet dit des erre » et envoyer → cliquer « Travailler sans le texte » → cliquer « Envoyer » → cliquer « Ce fil » → écrire « Je re-dépose le carnet de jardin dans cette conversation, pu » et envoyer → joindre le fichier
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 31](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-04/pas-31.png)
- Vu 2 fois.

### B-0080 — Le résultat voulu n'est pas obtenu (bloquant)

- **Ce que l'utilisateur voulait** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jar » et envoyer → cliquer « Envoyer » → cliquer « Précisions · répondues » → cliquer « Erreurs au jardin selon le carnet » → cliquer « Lire les ratés » → cliquer « erreurs » → écrire « Peux-tu résumer en 3 points les erreurs principales et la le » et envoyer → cliquer « Envoyer » → joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit concrètement de mes e » et envoyer → cliquer « J'ai cherché dans ton brain : il ne contient aucun carnet de jardin, seulement … » → écrire « Mon carnet de jardin a été déposé. Peux-tu maintenant résume » et envoyer → cliquer « Envoyer » → cliquer « Non merci » → cliquer « Lire la réponse » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » → cliquer « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jardin cette année ? » → joindre le fichier → écrire « Peux-tu résumer en 3 points les erreurs principales au jardi » et envoyer → cliquer « Envoyer » → cliquer « Lire la réponse » → écrire « Peux-tu relire maintenant le carnet de jardin que j'ai dépos » et envoyer → cliquer « Lire la réponse » → cliquer « azoth.tailaae476.ts.net:8443 » → écrire « Peux-tu maintenant me résumer ce que mon carnet dit des erre » et envoyer → cliquer « Travailler sans le texte » → cliquer « Envoyer » → cliquer « Ce fil » → écrire « Je re-dépose le carnet de jardin dans cette conversation, pu » et envoyer → joindre le fichier → écrire « Le carnet de jardin est maintenant déposé dans la conversati » et envoyer → joindre le fichier → écrire « Peux-tu maintenant me résumer ce que mon carnet dit des erre » et envoyer → attendre → attendre → attendre → attendre → attendre
- **Ce qui se passe** : {"export":{"ext":"docx","mots":["Corbenoue"]}}
- **Ce qui était attendu** : Le résultat voulu est obtenu dans le temps et le nombre de gestes prévus.
- **Capture** : ![pas 39](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-04/pas-39.png)
- Vu 1 fois.

### B-0014 — Un mot interne apparaît à l'écran (La Une) (majeur)

- **Ce que l'utilisateur voulait** : J'ai photographié la recette manuscrite du pain d'épices de ma grand-mère (je fournis la photo). Je veux la retranscrire dans une note propre, avec les ingrédients puis les étapes.
- **Les gestes qui y mènent** : joindre le fichier → joindre le fichier → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « J'ai une photo de la recette manuscrite du pain d'épices de  » et envoyer → cliquer « Envoyer » → écrire « Retranscris la photo que je viens de joindre en une note pro » et envoyer → cliquer « Fermer » → attendre → cliquer « Envoyer » → écrire « Je te demande de transformer la photo de la recette que je t » et envoyer → écrire «  » et envoyer → joindre le fichier → cliquer « Retirer l'image » → écrire « Je te demande de retranscrire la photo de la recette du pain » et envoyer
- **Ce qui se passe** : clé nue « recettJe » (page)
- **Ce qui était attendu** : Aucun nom interne à l'écran.
- **Capture** : ![pas 14](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-08/pas-14.png)
- Vu 2 fois.

### B-0015 — Un mot interne apparaît à l'écran (La Une) (majeur)

- **Ce que l'utilisateur voulait** : J'ai photographié la recette manuscrite du pain d'épices de ma grand-mère (je fournis la photo). Je veux la retranscrire dans une note propre, avec les ingrédients puis les étapes.
- **Les gestes qui y mènent** : joindre le fichier → joindre le fichier → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « J'ai une photo de la recette manuscrite du pain d'épices de  » et envoyer → cliquer « Envoyer » → écrire « Retranscris la photo que je viens de joindre en une note pro » et envoyer → cliquer « Fermer » → attendre → cliquer « Envoyer » → écrire « Je te demande de transformer la photo de la recette que je t » et envoyer → écrire «  » et envoyer → joindre le fichier → cliquer « Retirer l'image » → écrire « Je te demande de retranscrire la photo de la recette du pain » et envoyer → attendre
- **Ce qui se passe** : clé nue « recettJe » (page)
- **Ce qui était attendu** : Aucun nom interne à l'écran.
- **Capture** : ![pas 15](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-08/pas-15.png)
- Vu 8 fois.

### B-0016 — Un mot interne apparaît à l'écran (La Une) (majeur)

- **Ce que l'utilisateur voulait** : J'ai photographié la recette manuscrite du pain d'épices de ma grand-mère (je fournis la photo). Je veux la retranscrire dans une note propre, avec les ingrédients puis les étapes.
- **Les gestes qui y mènent** : joindre le fichier → joindre le fichier → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « J'ai une photo de la recette manuscrite du pain d'épices de  » et envoyer → cliquer « Envoyer » → écrire « Retranscris la photo que je viens de joindre en une note pro » et envoyer → cliquer « Fermer » → attendre → cliquer « Envoyer » → écrire « Je te demande de transformer la photo de la recette que je t » et envoyer → écrire «  » et envoyer → joindre le fichier → cliquer « Retirer l'image » → écrire « Je te demande de retranscrire la photo de la recette du pain » et envoyer → attendre → cliquer « On continue à discuter »
- **Ce qui se passe** : clé nue « recettJe » (page)
- **Ce qui était attendu** : Aucun nom interne à l'écran.
- **Capture** : ![pas 16](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-08/pas-16.png)
- Vu 1 fois.

### B-0017 — Un mot interne apparaît à l'écran (La Une) (majeur)

- **Ce que l'utilisateur voulait** : J'ai photographié la recette manuscrite du pain d'épices de ma grand-mère (je fournis la photo). Je veux la retranscrire dans une note propre, avec les ingrédients puis les étapes.
- **Les gestes qui y mènent** : joindre le fichier → joindre le fichier → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « J'ai une photo de la recette manuscrite du pain d'épices de  » et envoyer → cliquer « Envoyer » → écrire « Retranscris la photo que je viens de joindre en une note pro » et envoyer → cliquer « Fermer » → attendre → cliquer « Envoyer » → écrire « Je te demande de transformer la photo de la recette que je t » et envoyer → écrire «  » et envoyer → joindre le fichier → cliquer « Retirer l'image » → écrire « Je te demande de retranscrire la photo de la recette du pain » et envoyer → attendre → cliquer « On continue à discuter » → attendre → écrire « Peux-tu lire la photo du manuscrit du pain d'épices et me ré » et envoyer → attendre → attendre → cliquer « Go (recommandé) » → attendre → joindre le fichier → cliquer « Envoyer » → cliquer « notes de cuisine » → attendre → attendre → cliquer « Éditer »
- **Ce qui se passe** : clé nue « recettJe » (page)
- **Ce qui était attendu** : Aucun nom interne à l'écran.
- **Capture** : ![pas 28](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-08/pas-28.png)
- Vu 1 fois.

### B-0019 — Un mot interne apparaît à l'écran (La Une) (majeur)

- **Ce que l'utilisateur voulait** : J'ai photographié la recette manuscrite du pain d'épices de ma grand-mère (je fournis la photo). Je veux la retranscrire dans une note propre, avec les ingrédients puis les étapes.
- **Les gestes qui y mènent** : joindre le fichier → joindre le fichier → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « J'ai une photo de la recette manuscrite du pain d'épices de  » et envoyer → cliquer « Envoyer » → écrire « Retranscris la photo que je viens de joindre en une note pro » et envoyer → cliquer « Fermer » → attendre → cliquer « Envoyer » → écrire « Je te demande de transformer la photo de la recette que je t » et envoyer → écrire «  » et envoyer → joindre le fichier → cliquer « Retirer l'image » → écrire « Je te demande de retranscrire la photo de la recette du pain » et envoyer → attendre → cliquer « On continue à discuter » → attendre → écrire « Peux-tu lire la photo du manuscrit du pain d'épices et me ré » et envoyer → attendre → attendre → cliquer « Go (recommandé) » → attendre → joindre le fichier → cliquer « Envoyer » → cliquer « notes de cuisine » → attendre → attendre → cliquer « Éditer » → cliquer « Envoyer » → attendre → attendre → cliquer « Retranscription recette pain d'épices » → joindre le fichier → cliquer « Go (recommandé) » → attendre → attendre → cliquer « Positions »
- **Ce qui se passe** : clé nue « recettJe » (page)
- **Ce qui était attendu** : Aucun nom interne à l'écran.
- **Capture** : ![pas 37](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-08/pas-37.png)
- Vu 1 fois.

### B-0021 — L'écran reste occupé sans fin (La Une) (majeur)

- **Ce que l'utilisateur voulait** : Je fais une recherche sur l'histoire des canaux de navigation en France au XIXe siècle : je veux une fiche de synthèse de deux pages avec ses sources numérotées.
- **Les gestes qui y mènent** : écrire « Je fais une recherche sur l'histoire des canaux de navigatio » et envoyer → cliquer « Envoyer »
- **Ce qui se passe** : occupé plus de 180 s
- **Ce qui était attendu** : L'écran redevient disponible en moins de trois minutes.
- **Capture** : ![pas 2](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-09/pas-2.png)
- Vu 1 fois.

### B-0022 — L'écran reste occupé sans fin (Documenter) (majeur)

- **Ce que l'utilisateur voulait** : Je fais une recherche sur l'histoire des canaux de navigation en France au XIXe siècle : je veux une fiche de synthèse de deux pages avec ses sources numérotées.
- **Les gestes qui y mènent** : écrire « Je fais une recherche sur l'histoire des canaux de navigatio » et envoyer → cliquer « Envoyer » → attendre → cliquer « « plan Becquey canaux de jonction France » — consulter la thèse Histoire des rel » → cliquer « Envoyer »
- **Ce qui se passe** : occupé plus de 180 s
- **Ce qui était attendu** : L'écran redevient disponible en moins de trois minutes.
- **Capture** : ![pas 5](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-09/pas-5.png)
- Vu 1 fois.

### B-0023 — Une erreur s'affiche (Documenter) (majeur)

- **Ce que l'utilisateur voulait** : Je fais une recherche sur l'histoire des canaux de navigation en France au XIXe siècle : je veux une fiche de synthèse de deux pages avec ses sources numérotées.
- **Les gestes qui y mènent** : écrire « Je fais une recherche sur l'histoire des canaux de navigatio » et envoyer → cliquer « Envoyer » → attendre → cliquer « « plan Becquey canaux de jonction France » — consulter la thèse Histoire des rel » → cliquer « Envoyer » → attendre
- **Ce qui se passe** : SAFO n'a pas pu répondre
- **Ce qui était attendu** : Aucune erreur ; sinon, une phrase qui dit quoi faire.
- **Capture** : ![pas 6](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-09/pas-6.png)
- Vu 1 fois.

### B-0032 — Une erreur passe inaperçue (La Une) (majeur)

- **Ce que l'utilisateur voulait** : J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce que j'y ai écrit sur le verger et en faire un résumé dans une nouvelle note.
- **Les gestes qui y mènent** : joindre le fichier → cliquer « notes » → écrire « Tu as importé « Carnet de jardin » dans la bibliothèque. Je  » et envoyer
- **Ce qui se passe** : error notification du système : org.freedesktop.DBus.Error.ServiceUnknown: The name org.freedesktop.Notifications was not provided by any .service files
- **Ce qui était attendu** : Aucune erreur, même invisible.
- **Capture** : ![pas 3](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-15/pas-3.png)
- Vu 6 fois.

### B-0033 — Une erreur passe inaperçue (La Une) (majeur)

- **Ce que l'utilisateur voulait** : J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce que j'y ai écrit sur le verger et en faire un résumé dans une nouvelle note.
- **Les gestes qui y mènent** : joindre le fichier → cliquer « notes » → écrire « Tu as importé « Carnet de jardin » dans la bibliothèque. Je  » et envoyer
- **Ce qui se passe** : ipc-refus notify_system org.freedesktop.DBus.Error.ServiceUnknown: The name org.freedesktop.Notifications was not provided by any .service files
- **Ce qui était attendu** : Aucune erreur, même invisible.
- **Capture** : ![pas 3](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/n20261210-15/pas-3.png)
- Vu 6 fois.

### B-0045 — L'écran reste occupé sans fin (Notes) (majeur)

- **Ce que l'utilisateur voulait** : Je prépare pour l'association du village un petit dossier illustré sur l'histoire de notre moulin à eau, à imprimer en A4.
- **Les gestes qui y mènent** : écrire « Qu'est-ce que l'on sait en général de l'histoire des moulins » et envoyer → cliquer « On continue à discuter » → écrire « Cherche-moi des sources sérieuses sur l'histoire des moulins » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « « Les moulins hydrauliques à l'Époque moderne : L'exemple du bassin versant de l » → cliquer « Envoyer » → cliquer « « L'apport des sources écrites à l'archéologie du moulin à eau médiéval » — arti » → cliquer « Envoyer » → cliquer « Passer » → cliquer « Notes » → écrire « Le moulin de Pierrefade a été construit en 1949, d'après les » → cliquer « Non merci » → écrire « Complète ma note avec ce que disent les sources sur le trava » et envoyer
- **Ce qui se passe** : occupé plus de 180 s
- **Ce qui était attendu** : L'écran redevient disponible en moins de trois minutes.
- **Capture** : ![pas 14](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-01/pas-14.png)
- Vu 1 fois.

### B-0046 — Une erreur s'affiche (Notes) (majeur)

- **Ce que l'utilisateur voulait** : Je prépare pour l'association du village un petit dossier illustré sur l'histoire de notre moulin à eau, à imprimer en A4.
- **Les gestes qui y mènent** : écrire « Qu'est-ce que l'on sait en général de l'histoire des moulins » et envoyer → cliquer « On continue à discuter » → écrire « Cherche-moi des sources sérieuses sur l'histoire des moulins » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « « Les moulins hydrauliques à l'Époque moderne : L'exemple du bassin versant de l » → cliquer « Envoyer » → cliquer « « L'apport des sources écrites à l'archéologie du moulin à eau médiéval » — arti » → cliquer « Envoyer » → cliquer « Passer » → cliquer « Notes » → écrire « Le moulin de Pierrefade a été construit en 1949, d'après les » → cliquer « Non merci » → écrire « Complète ma note avec ce que disent les sources sur le trava » et envoyer → attendre → cliquer « Python · 66 Mo »
- **Ce qui se passe** : Le téléchargement a échoué (pyodide.mjs : aucune source n'a donné le fichier attendu, rien n'a été gardé (https://scribb.ch/modeles/1/python/pyodide.mjs : error sending request for url (https://scribb
- **Ce qui était attendu** : Aucune erreur ; sinon, une phrase qui dit quoi faire.
- **Capture** : ![pas 16](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-01/pas-16.png)
- Vu 1 fois.

### B-0047 — Une erreur passe inaperçue (Notes) (majeur)

- **Ce que l'utilisateur voulait** : Je prépare pour l'association du village un petit dossier illustré sur l'histoire de notre moulin à eau, à imprimer en A4.
- **Les gestes qui y mènent** : écrire « Qu'est-ce que l'on sait en général de l'histoire des moulins » et envoyer → cliquer « On continue à discuter » → écrire « Cherche-moi des sources sérieuses sur l'histoire des moulins » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « « Les moulins hydrauliques à l'Époque moderne : L'exemple du bassin versant de l » → cliquer « Envoyer » → cliquer « « L'apport des sources écrites à l'archéologie du moulin à eau médiéval » — arti » → cliquer « Envoyer » → cliquer « Passer » → cliquer « Notes » → écrire « Le moulin de Pierrefade a été construit en 1949, d'après les » → cliquer « Non merci » → écrire « Complète ma note avec ce que disent les sources sur le trava » et envoyer → attendre → cliquer « Python · 66 Mo »
- **Ce qui se passe** : ipc-refus local_models_download pyodide.mjs : aucune source n'a donné le fichier attendu, rien n'a été gardé (https://scribb.ch/modeles/1/python/pyodide.mjs : error sending request for url (https://scribb.ch/modeles/1/python/pyodide
- **Ce qui était attendu** : Aucune erreur, même invisible.
- **Capture** : ![pas 16](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-01/pas-16.png)
- Vu 1 fois.

### B-0048 — L'écran reste occupé sans fin (Notes) (majeur)

- **Ce que l'utilisateur voulait** : Je prépare pour l'association du village un petit dossier illustré sur l'histoire de notre moulin à eau, à imprimer en A4.
- **Les gestes qui y mènent** : écrire « Qu'est-ce que l'on sait en général de l'histoire des moulins » et envoyer → cliquer « On continue à discuter » → écrire « Cherche-moi des sources sérieuses sur l'histoire des moulins » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « « Les moulins hydrauliques à l'Époque moderne : L'exemple du bassin versant de l » → cliquer « Envoyer » → cliquer « « L'apport des sources écrites à l'archéologie du moulin à eau médiéval » — arti » → cliquer « Envoyer » → cliquer « Passer » → cliquer « Notes » → écrire « Le moulin de Pierrefade a été construit en 1949, d'après les » → cliquer « Non merci » → écrire « Complète ma note avec ce que disent les sources sur le trava » et envoyer → attendre → cliquer « Python · 66 Mo » → attendre → cliquer « Plus tard » → cliquer « Envoyer »
- **Ce qui se passe** : occupé plus de 180 s
- **Ce qui était attendu** : L'écran redevient disponible en moins de trois minutes.
- **Capture** : ![pas 19](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-01/pas-19.png)
- Vu 1 fois.

### B-0049 — L'écran reste occupé sans fin (Plan) (majeur)

- **Ce que l'utilisateur voulait** : Je prépare pour l'association du village un petit dossier illustré sur l'histoire de notre moulin à eau, à imprimer en A4.
- **Les gestes qui y mènent** : écrire « Qu'est-ce que l'on sait en général de l'histoire des moulins » et envoyer → cliquer « On continue à discuter » → écrire « Cherche-moi des sources sérieuses sur l'histoire des moulins » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → cliquer « « Les moulins hydrauliques à l'Époque moderne : L'exemple du bassin versant de l » → cliquer « Envoyer » → cliquer « « L'apport des sources écrites à l'archéologie du moulin à eau médiéval » — arti » → cliquer « Envoyer » → cliquer « Passer » → cliquer « Notes » → écrire « Le moulin de Pierrefade a été construit en 1949, d'après les » → cliquer « Non merci » → écrire « Complète ma note avec ce que disent les sources sur le trava » et envoyer → attendre → cliquer « Python · 66 Mo » → attendre → cliquer « Plus tard » → cliquer « Envoyer » → attendre
- **Ce qui se passe** : occupé plus de 180 s
- **Ce qui était attendu** : L'écran redevient disponible en moins de trois minutes.
- **Capture** : ![pas 20](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-01/pas-20.png)
- Vu 8 fois.

### B-0052 — etape_manquee (Plan) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner
- **Ce qui se passe** : étape « note-main » : abandon : SAFO ne propose pas : corriger le texte de la partie 1 en recopiant exactement le passage du col de Ravenouille
- **Ce qui était attendu** : 
- **Capture** : ![pas 34](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-34.png)
- Vu 1 fois.

### B-0055 — etape_manquee (Plan) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle »
- **Ce qui se passe** : étape « retour-note » : 0 mots de note, témoin absent
- **Ce qui était attendu** : 
- **Capture** : ![pas 92](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-92.png)
- Vu 1 fois.

### B-0056 — L'écran reste occupé sans fin (La Une) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer
- **Ce qui se passe** : occupé plus de 180 s
- **Ce qui était attendu** : L'écran redevient disponible en moins de trois minutes.
- **Capture** : ![pas 103](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-103.png)
- Vu 2 fois.

### B-0057 — etape_manquee (Plan) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer → attendre → cliquer « Envoyer » → cliquer « Rédiger 3 parties → Plan (recommandé) » → attendre → écrire « Je veux un plan en quatre étapes de marche seulement : garde » → écrire « Fais-moi un plan du guide en quatre étapes de marche seuleme » → attendre → attendre → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → attendre → cliquer « Texte de la partie 2 » → écrire « Fais-moi un plan du guide en quatre étapes de marche pour ma » → cliquer « Appliquer au bloc « Partie 1 » » → cliquer « Appliquer au bloc « Partie 1 » » → écrire « Ajoute une image du col au début, pour la couverture du guid »
- **Ce qui se passe** : étape « plan » : 7 partie(s) de plan, contenu absent
- **Ce qui était attendu** : 
- **Capture** : ![pas 124](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-124.png)
- Vu 1 fois.

### B-0058 — contexte_perdu (Plan) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer → attendre → cliquer « Envoyer » → cliquer « Rédiger 3 parties → Plan (recommandé) » → attendre → écrire « Je veux un plan en quatre étapes de marche seulement : garde » → écrire « Fais-moi un plan du guide en quatre étapes de marche seuleme » → attendre → attendre → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → attendre → cliquer « Texte de la partie 2 » → écrire « Fais-moi un plan du guide en quatre étapes de marche pour ma » → cliquer « Appliquer au bloc « Partie 1 » » → cliquer « Appliquer au bloc « Partie 1 » » → écrire « Ajoute une image du col au début, pour la couverture du guid »
- **Ce qui se passe** : étape « plan » : 7 partie(s) de plan, contenu absent
- **Ce qui était attendu** : 
- **Capture** : ![pas 124](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-124.png)
- Vu 1 fois.

### B-0060 — contexte_perdu (Illustrer) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer → attendre → cliquer « Envoyer » → cliquer « Rédiger 3 parties → Plan (recommandé) » → attendre → écrire « Je veux un plan en quatre étapes de marche seulement : garde » → écrire « Fais-moi un plan du guide en quatre étapes de marche seuleme » → attendre → attendre → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → attendre → cliquer « Texte de la partie 2 » → écrire « Fais-moi un plan du guide en quatre étapes de marche pour ma » → cliquer « Appliquer au bloc « Partie 1 » » → cliquer « Appliquer au bloc « Partie 1 » » → écrire « Ajoute une image du col au début, pour la couverture du guid » → cliquer « Envoyer » → attendre → cliquer « Illustrer » → attendre → cliquer « Illustrer » → cliquer « Consigne » → écrire « Une image du col pour la couverture du guide. » → cliquer « Générer » → cliquer « Plan »
- **Ce qui se passe** : étape « image-contexte » : le témoin n'est pas dans la description de l'image
- **Ce qui était attendu** : 
- **Capture** : ![pas 133](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-133.png)
- Vu 1 fois.

### B-0061 — etape_manquee (Plan) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer → attendre → cliquer « Envoyer » → cliquer « Rédiger 3 parties → Plan (recommandé) » → attendre → écrire « Je veux un plan en quatre étapes de marche seulement : garde » → écrire « Fais-moi un plan du guide en quatre étapes de marche seuleme » → attendre → attendre → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → attendre → cliquer « Texte de la partie 2 » → écrire « Fais-moi un plan du guide en quatre étapes de marche pour ma » → cliquer « Appliquer au bloc « Partie 1 » » → cliquer « Appliquer au bloc « Partie 1 » » → écrire « Ajoute une image du col au début, pour la couverture du guid » → cliquer « Envoyer » → attendre → cliquer « Illustrer » → attendre → cliquer « Illustrer » → cliquer « Consigne » → écrire « Une image du col pour la couverture du guide. » → cliquer « Générer » → cliquer « Plan » → cliquer « Texte de la partie 6 » → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures de  » → écrire « Ce qu'il faut emporter
Prends une gourde et des chaussures a » → cliquer « Texte de la partie 7 » → écrire « Prévoir des couches supplémentaires
Le vent et la pluie peuv » → écrire « Prévoir des couches supplémentaires
Le vent et la pluie peuv » → écrire « Ce qu'il faut emporter
Prépare ta gourde et des chaussures a » → attendre → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures ada » → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures de  » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prévoir une gourde bien remplie, des  » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 »
- **Ce qui se passe** : étape « plan-main » : 7 partie(s) de plan, contenu absent
- **Ce qui était attendu** : 
- **Capture** : ![pas 156](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-156.png)
- Vu 1 fois.

### B-0062 — contexte_perdu (Plan) (majeur)

- **Ce que l'utilisateur voulait** : Je fais un petit guide d'une randonnée en montagne pour le club, illustré, à plier en livret.
- **Les gestes qui y mènent** : écrire « Dis-moi ce qu'il faut mettre dans un bon guide de randonnée  » et envoyer → cliquer « Envoyer » → cliquer « Envoyer » → attendre → cliquer « Reprendre la main » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → cliquer « Notes » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Annuler la frappe » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → cliquer « Texte de la partie 1 » → abandonner → écrire « Le col de Ravenouille se franchit en 9 minutes depuis le ref » → écrire « Dis-moi deux conseils de sécurité essentiels pour une randon » → écrire « , avec des sources » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Plan » → cliquer « La Une » → écrire « Donne-moi des conseils de sécurité en montagne pour des débu » et envoyer → cliquer « Envoyer » → cliquer « 23 sources » → attendre → cliquer « S+ » → attendre → cliquer « S+ » → cliquer « Notes » → cliquer « Plan » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Notes » → cliquer « Demander au modèle » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → cliquer « Appliquer au bloc « Partie 4 » » → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « La Une » → cliquer « Plan » → cliquer « Texte de la partie 1 » → cliquer « La Une » → écrire « Mon guide doit être un livret à plier. Le plan doit être en  » et envoyer → attendre → cliquer « Envoyer » → cliquer « Rédiger 3 parties → Plan (recommandé) » → attendre → écrire « Je veux un plan en quatre étapes de marche seulement : garde » → écrire « Fais-moi un plan du guide en quatre étapes de marche seuleme » → attendre → attendre → écrire « Fais-moi un plan du guide en quatre étapes de marche. » → cliquer « Envoyer » → attendre → attendre → attendre → attendre → cliquer « Texte de la partie 1 » → attendre → cliquer « Texte de la partie 2 » → écrire « Fais-moi un plan du guide en quatre étapes de marche pour ma » → cliquer « Appliquer au bloc « Partie 1 » » → cliquer « Appliquer au bloc « Partie 1 » » → écrire « Ajoute une image du col au début, pour la couverture du guid » → cliquer « Envoyer » → attendre → cliquer « Illustrer » → attendre → cliquer « Illustrer » → cliquer « Consigne » → écrire « Une image du col pour la couverture du guide. » → cliquer « Générer » → cliquer « Plan » → cliquer « Texte de la partie 6 » → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures de  » → écrire « Ce qu'il faut emporter
Prends une gourde et des chaussures a » → cliquer « Texte de la partie 7 » → écrire « Prévoir des couches supplémentaires
Le vent et la pluie peuv » → écrire « Prévoir des couches supplémentaires
Le vent et la pluie peuv » → écrire « Ce qu'il faut emporter
Prépare ta gourde et des chaussures a » → attendre → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures ada » → écrire « Ce qu'il faut emporter
Prends une gourde, des chaussures de  » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prévoir une gourde bien remplie, des  » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie, des c » → écrire « Ce qu'il faut emporter
Prends une gourde bien remplie et des » → cliquer « Texte de la partie 7 »
- **Ce qui se passe** : étape « plan-main » : 7 partie(s) de plan, contenu absent
- **Ce qui était attendu** : 
- **Capture** : ![pas 156](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-02/pas-156.png)
- Vu 1 fois.

### B-0064 — safo_sans_proposition (Documenter) (majeur)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? »
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 20](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-20.png)
- Vu 1 fois.

### B-0071 — etape_manquee (Documenter) (majeur)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Je viens de relire l'intégralité de votre coffre, et d'y chercher « tomates », … » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Autre » → cliquer « Je colle le texte ici » → cliquer « Envoyer » → écrire « Je viens de déposer mon « Carnet de jardin » : relis-le dire » et envoyer → cliquer « Je viens de relire votre coffre. La liste est toujours la même : 14 documents. … » → écrire « Relis le texte du Carnet de jardin mot à mot et dis-moi, dan » et envoyer → cliquer « J'ai reloué mot à mot l'ensemble du coffre, 14 documents, et j'ai cherché dans … » → écrire « Puisque tu dis que le texte du Carnet de jardin n'est pas da » et envoyer
- **Ce qui se passe** : étape « chercher-notes » : 0 source(s), dont 0 de ses notes
- **Ce qui était attendu** : 
- **Capture** : ![pas 41](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-41.png)
- Vu 1 fois.

### B-0072 — outil_absent (Documenter) (majeur)

- **Ce que l'utilisateur voulait** : À partir de mes notes de jardin, je veux une fiche de synthèse de ma saison au potager, à imprimer.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Garder la Une » → écrire « J'ai déposé mon « Carnet de jardin » : relis-le directement  » et envoyer → cliquer « Envoyer » → cliquer « dépôt manquant possible » → cliquer « tomates » → cliquer « Je relis le contenu de ton coffre tel que m'est rendu. Il compte quatorze docum… » → cliquer « Comment vérifier le nom exact du fichier « Carnet de jardin » ? » → cliquer « Envoyer » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Le nom exact « Carnet de jardin » n'apparaît pas dans la liste des documents de… » → écrire « Le fichier « Carnet de jardin » est dans mes fichiers. Relis » et envoyer → cliquer « Envoyer » → joindre le fichier → cliquer « Plus d'actions » → cliquer « Afficher le menu » → cliquer « Replier le menu » → écrire « Le fichier « Carnet de jardin » est bien déposé. Cherche-y d » et envoyer → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Envoyer » → écrire « Le texte du « Carnet de jardin » n'est pas dans le fil, donc » et envoyer → cliquer « Synthèse » → cliquer « Je viens de relire l'entireté de votre coffre : 14 documents, 4 convertis en no… » → cliquer « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) » → écrire « Merci de vérifier. Puisque je veux une fiche de synthèse de  » et envoyer → cliquer « Je viens de relire l'intégralité de votre coffre, et d'y chercher « tomates », … » → cliquer « Qu'est-ce que mes notes disent sur les tomates ? » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → cliquer « Aucune mention de tomates dans tes documents : la recherche a renvoyé des extra… » → écrire « Qu'est-ce que mes notes disent sur les tomates ? » et envoyer → cliquer « Autre » → cliquer « Je colle le texte ici » → cliquer « Envoyer » → écrire « Je viens de déposer mon « Carnet de jardin » : relis-le dire » et envoyer → cliquer « Je viens de relire votre coffre. La liste est toujours la même : 14 documents. … » → écrire « Relis le texte du Carnet de jardin mot à mot et dis-moi, dan » et envoyer → cliquer « J'ai reloué mot à mot l'ensemble du coffre, 14 documents, et j'ai cherché dans … » → écrire « Puisque tu dis que le texte du Carnet de jardin n'est pas da » et envoyer
- **Ce qui se passe** : étape « chercher-notes » : tool:library_search, tool:babbel_lire jamais proposé
- **Ce qui était attendu** : 
- **Capture** : ![pas 41](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-03/pas-41.png)
- Vu 1 fois.

### B-0074 — Une erreur passe inaperçue (La Une) (majeur)

- **Ce que l'utilisateur voulait** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jar » et envoyer → cliquer « Envoyer »
- **Ce qui se passe** : error notification du système : org.freedesktop.DBus.Error.ServiceUnknown: The name org.freedesktop.Notifications was not provided by any .service files
- **Ce qui était attendu** : Aucune erreur, même invisible.
- **Capture** : ![pas 3](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-04/pas-3.png)
- Vu 1 fois.

### B-0075 — Une erreur passe inaperçue (La Une) (majeur)

- **Ce que l'utilisateur voulait** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jar » et envoyer → cliquer « Envoyer »
- **Ce qui se passe** : ipc-refus notify_system org.freedesktop.DBus.Error.ServiceUnknown: The name org.freedesktop.Notifications was not provided by any .service files
- **Ce qui était attendu** : Aucune erreur, même invisible.
- **Capture** : ![pas 3](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-04/pas-3.png)
- Vu 1 fois.

### B-0076 — safo_sans_proposition (La Une) (majeur)

- **Ce que l'utilisateur voulait** : À partir de mon carnet de jardin, je veux un article de blog sur ce que le potager m'a appris cette année, avec une image.
- **Les gestes qui y mènent** : joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit de mes erreurs au jar » et envoyer → cliquer « Envoyer » → cliquer « Précisions · répondues » → cliquer « Erreurs au jardin selon le carnet » → cliquer « Lire les ratés » → cliquer « erreurs » → écrire « Peux-tu résumer en 3 points les erreurs principales et la le » et envoyer → cliquer « Envoyer » → joindre le fichier → écrire « Qu'est-ce que mon carnet de jardin dit concrètement de mes e » et envoyer → cliquer « J'ai cherché dans ton brain : il ne contient aucun carnet de jardin, seulement … »
- **Ce qui se passe** : étape « chercher-notes » : rien de proposé après la demande
- **Ce qui était attendu** : 
- **Capture** : ![pas 12](/home/lea/factory-scripts/factory/nuits/2026-12-10/jeux/p20261210-04/pas-12.png)
- Vu 1 fois.

### B-0081 — L'écran reste occupé sans fin (Notes) (majeur)

- **Ce qui se passe** : occupé plus de 180 s
- **Ce qui était attendu** : L'écran redevient disponible en moins de trois minutes.
- Vu 1 fois.

## Bugs revenus

Aucun.

## Instables (vus une fois sur deux au rejeu)

Aucun.

## Le carnet

Ce que l'utilisateur simulé disait vouloir quand il a abandonné :

- Je veux une bannière pour la page LinkedIn de mon association de jardiniers, avec son nom « Les Jardins de Léa » et une image de potager. — « plus rien n'est proposé par l'assistante »
- Je déménage dans un mois : je veux la liste de ce que je dois faire, semaine par semaine sur quatre semaines, dans une note que je garde et que j'exporte en fichier texte. — « trois actions sans effet ni progrès »
- Je fais une recherche sur l'histoire des canaux de navigation en France au XIXe siècle : je veux une fiche de synthèse de deux pages avec ses sources numérotées. — « plus rien n'est proposé par l'assistante »
- J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce que j'y ai écrit sur le verger et en faire un résumé dans une nouvelle note. — « trois actions sans effet ni progrès »
- Je veux la vignette de ma vidéo « Mon premier potager en carrés », avec une image et le titre bien lisible. — « trois actions sans effet ni progrès »
- Je dois écrire une note de synthèse de trois parties sur le télétravail dans les petites entreprises, avec un plan validé avant de rédiger, en document Word. — « trois actions sans effet ni progrès »

## Crédits et arrêt

- Crédits dépensés : 29 (plafond 150).
- Arrêt : 06:00, tous les scénarios joués ; processus restants : 0.

## Les scénarios

| scénario | qui | abouti | gestes | jalons | sans blocage |
|---|---|---|---|---|---|
| J'ai reçu la réclamation d'un client (je la fournis). Je veux une répo | novice | oui | 2 | 1/1 | 48 s |
| Je veux une bannière pour la page LinkedIn de mon association de jardi | suit-safo | non (abandon) | 3 | 0/3 | 1 min 06 s |
| Je révise la Révolution française : je veux une fiche de révision d'un | distrait | non (temps) | 47 | 1/2 | 6 min 53 s |
| J'invente un univers de jeu de rôle, un archipel de cinq îles. Je veux | presse | non (temps) | 5 | 0/4 | 12 min 37 s |
| Je déménage dans un mois : je veux la liste de ce que je dois faire, s | distrait | non (abandon) | 21 | 0/2 | 2 min 12 s |
| Je veux le faire-part de naissance de Léa, née le 3 mai, avec une illu | methodique | non (temps) | 46 | 1/3 | 2 min 25 s |
| Mon sujet de dissertation : « Peut-on apprendre à être heureux ? ». Je | distrait | non (meneur_invalide) | 2 | 0/2 | 53 s |
| J'ai photographié la recette manuscrite du pain d'épices de ma grand-m | distrait | non (erreur : WebDriver POST /element/node-75FBDEA8-D9B6-4EE6-B77B-E495A8FE0165/value : stale element reference Node with identifier 'node-75FBDEA8-D9B6-4EE6-B77B-E495A8FE0165' was not found) | 44 | 0/1 | 7 min 07 s |
| Je fais une recherche sur l'histoire des canaux de navigation en Franc | suit-safo | non (abandon) | 8 | 1/3 | 8 min 54 s |
| Je veux écrire une lettre à ma mairie pour demander un emplacement de  | novice | non (temps) | 27 | 1/3 | 2 min 34 s |
| Je prépare la réunion d'équipe de lundi : je veux un ordre du jour en  | presse | non (meneur_invalide) | 2 | 0/2 | 47 s |
| Je monte un dossier de demande de subvention pour un jardin partagé :  | novice | non (meneur_invalide) | 2 | 0/2 | 48 s |
| Je déménage dans un mois : je veux la liste de ce que je dois faire, s | novice | non (temps) | 79 | 0/2 | 2 min 07 s |
| Je monte un dossier de demande de subvention pour un jardin partagé :  | presse | oui | 14 | 2/2 | 3 min 15 s |
| J'ai un carnet de jardin en notes, que j'importe. Je veux retrouver ce | methodique | non (abandon) | 22 | 1/2 | 3 min 21 s |
| Je monte un dossier de demande de subvention pour un jardin partagé :  | novice | non (meneur_invalide) | 2 | 0/2 | 49 s |
| J'ai un texte à commenter (je le fournis). Je veux un plan de commenta | presse | non (erreur : WebDriver POST /element/node-5BEC01E2-73BD-4D15-AB19-C3F965089046/value : invalid argument Missing text parameter) | 3 | 0/3 | 1 min 32 s |
| Je veux la vignette de ma vidéo « Mon premier potager en carrés », ave | novice | non (abandon) | 19 | 2/3 | 4 min 06 s |
| Je dois écrire une note de synthèse de trois parties sur le télétravai | novice | non (abandon) | 53 | 2/3 | 2 min 29 s |
| Je veux la vignette de ma vidéo « Mon premier potager en carrés », ave | novice | non (meneur_invalide) | 2 | 0/3 | 44 s |
| Je prépare pour l'association du village un petit dossier illustré sur | distrait | non (temps) | 27 | 3/12 | 35 min 25 s |
| Je fais un petit guide d'une randonnée en montagne pour le club, illus | methodique | non (temps) | 163 | 3/11 | 4 min 34 s |
| À partir de mes notes de jardin, je veux une fiche de synthèse de ma s | methodique | non (temps) | 65 | 1/9 | 22 min 33 s |
| À partir de mon carnet de jardin, je veux un article de blog sur ce qu | methodique | non (temps) | 39 | 0/10 | 12 min 00 s |
