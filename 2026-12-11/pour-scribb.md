# Pour SCRIBB (poste de développement) — nuit du 2026-12-11

Paquet : SCRIBB_0.1.37_amd64.deb. 4 constat(s), sans doublon. Non rejoués : à confirmer de votre côté.

## 1. erreur_montree (majeur) — reseaux-banniere-x

- **Projet de l'utilisateur** : Je veux une bannière pour mon compte « Vélo et Ville », avec une image de piste cyclable et le nom bien lisible, en image JPEG.
- **Scénario** : n20261211-07, pas 5, répondait MAESTRO_A
- **Dernier message tapé** : « Je veux une bannière pour mon compte Vélo et Ville : une image de piste cyclable avec le nom « Vélo et Ville » bien lisible, en JPEG. »
- **Geste** : cliquer « Je la génère »
- **Constat** : Le générateur d'images est occupé. Réessayez dans un instant.
- **Dernière réponse de l'assistante** (image/flux2-klein-4b) :

> Le générateur d'images est occupé. Réessayez dans un instant.

```
ONGLET : Illustrer
OCCUPÉ : non
BULLE DE SAFO : « La tâche s'est arrêtée sans aboutir »
ERREUR : Le générateur d'images est occupé. Réessayez dans un instant.
```

## 2. erreur_cachee (majeur) — reseaux-banniere-x

- **Projet de l'utilisateur** : Je veux une bannière pour mon compte « Vélo et Ville », avec une image de piste cyclable et le nom bien lisible, en image JPEG.
- **Scénario** : n20261211-07, pas 5, répondait MAESTRO_A
- **Dernier message tapé** : « Je veux une bannière pour mon compte Vélo et Ville : une image de piste cyclable avec le nom « Vélo et Ville » bien lisible, en JPEG. »
- **Geste** : cliquer « Je la génère »
- **Constat** : ipc-refus image_generate busy
- **Dernière réponse de l'assistante** (image/flux2-klein-4b) :

> Le générateur d'images est occupé. Réessayez dans un instant.

```
ONGLET : Illustrer
OCCUPÉ : non
BULLE DE SAFO : « La tâche s'est arrêtée sans aboutir »
ERREUR : Le générateur d'images est occupé. Réessayez dans un instant.
```

## 3. erreur_cachee (majeur) — famille-faire-part

- **Projet de l'utilisateur** : Je veux le faire-part de naissance de Léa, née le 3 mai, avec une illustration douce, prêt à imprimer.
- **Scénario** : n20261211-09, pas 3, répondait MAESTRO_A
- **Dernier message tapé** : « Fais-moi un faire-part de naissance de Léa, née le 3 mai, avec une illustration douce et prêt à imprimer. »
- **Geste** : cliquer « Je cherche une image libre de droits »
- **Constat** : ipc-refus free_image_thumb unreachable
- **Dernière réponse de l'assistante** (orchestrateur/MAESTRO_A) :

> **Elle est née**
> 
> Léa
> 
> 3 mai
> 
> ---
> 
> *Petite lumière venue en mai,*
> *elle a ouvert le monde*
> *et le monde s'est fait plus doux.*
> 
> [Nom du papa]
> [Nom de la maman]
> 
> *Nous vous invitons à rejoindre*
> *notre joie.*
> 
> ---
> 
> Je propose de passer à l'onglet Illustrer pour la douceur visuelle, puis à Produire pour la mise en page prête à imprimer.

```
ONGLET : Illustrer
OCCUPÉ : non
BULLE DE SAFO : « Dis ce qu'il faut changer : je l'ajoute à la consigne »
ERREUR : aucune
```

## 4. deux_fiches (majeur) — asso-statuts-resume

- **Projet de l'utilisateur** : Voici les statuts de mon association (je les fournis). Je veux savoir en dix lignes ce qu'un nouvel adhérent doit retenir, et le garder dans une note.
- **Scénario** : n20261211-11, pas 1, répondait MAESTRO_A
- **Dernier message tapé** : « Voici les statuts de mon association : le bureau est élu pour 3 ans, les assemblées générales sont annuelles, la trésorerie est sous contrôle de deux trésoriers, le conseil de discipline a 5 membres, les adhésions sont annuelles. Fais-moi une synthèse d'une page, en dix lignes, de ce qu'un nouvel adhérent doit retenir, et mets-la dans une note. »
- **Geste** : ecrire « Écrivez votre message… (Entrée pour envoyer, Maj+Entrée pour saut de ligne) »
- **Constat** : mode-switch-ask, reply-route-ask
- **Dernière réponse de l'assistante** (orchestrateur/MAESTRO_A) :

> Vous adhérez à une association dont le cycle annuel est organisé autour de l'assemblée générale, où se prennent les grandes décisions et où s'élisent les membres du bureau.
> Le bureau, élu pour un mandat de trois ans, assure la direction de l'association au quotidien et représente la structure auprès des partenaires et des institutions.
> Chaque année, vous êtes convié à l'assemblée générale, qui consacre un bilan sur l'activité, la trésorerie et les perspectives de l'association.
> Les adhésions sont annuelles, ce qui signifie que votre engagement se renouvelle chaque année et qu'aucun renouvellement n'est exigé au-delà.
> La gestion financière est placée sous le contrôle de deux trésoriers, ce qui garantit une vigilance partagée sur les dépenses et les recettes.
> Le conseil de discipline, composé de cinq membres, veille à l'application des règles internes de l'association et traite les cas d'irrégularité ou de faute.
> En tant qu'adhérent, vous bénéficiez des droits inscrits dans les statuts, dont le droit de vote en assemblée générale et le droit d'être informé des décisions.
> Votre participation à l'activité de l'association — assemblées, commissions, actions — est encouragée, sans obligation de présence à chaque séance.
> Le bureau vous recontacte en cas d'urgence ou de nécessité de décision, et vous peut être sollicité pour une mission ou une contribution.
> En cas de désaccord ou de situation difficile, vous pouvez vous rapprocher du conseil de discipline, qui dispose du pouvoir de sanction ou de médiation.

```
ONGLET : La Une
OCCUPÉ : non
BULLE DE SAFO : « Ta réponse est prête »
ERREUR : aucune
```
