---
title: "Configurer une classe à partir de Canvas"
description: "Ouvrez un module Canvas, configurez la classe dans Examina, publiez le lien et vérifiez ce que voient les apprenants."
translation_source: user-guides/standalone-proctoring/canvas-set-up-class.md
translation_source_sha256: 5a03c85c8da230b4c7a2a3f7675d536726076cf96f61b43e301e979ff7208230
---

# Configurer une classe à partir de Canvas

Créez une classe Examina à partir du module Canvas où les apprenants la trouveront. Dans cet exemple, vous ajoutez la **Classe Nord** au cours **Atelier de communication avec la clientèle**, après deux activités de préparation. Créez un lien distinct pour la **Classe Sud** si les deux salles utilisent le même cours.

## Avant de commencer

- Dans Canvas, utilisez un compte enseignant autorisé à gérer le module de destination et à publier ses éléments.
- Dans Examina, utilisez un compte racine ou administrateur vérifié, autorisé à gérer les classes en surveillance indépendante dans l’organisation qui détient l’inscription Canvas active. Gardez votre session ouverte ou préparez-vous à vous connecter lorsque le nouvel onglet Examina s’ouvrira.
- Demandez à votre administrateur LMS de confirmer que l’[intégration Canvas LTI 1.3](../../integrations/canvas-lms.md) existante offre l’option de liaison directe pour les classes Examina dans le menu du module, ouvre les liens des apprenants dans une nouvelle fenêtre et partage leurs noms. Pour l’appel, activez le service de liste des participants et des rôles (NRPS) dans l’outil Canvas et l’inscription Examina.

Sélectionnez une image pour l’ouvrir en taille réelle. Les captures Canvas proviennent d’un cours local, avec un élément d’exemple préparé pour les étapes de publication. Les captures Examina montrent l’interface de l’application avec des données fictives. Le nom de l’option est configuré dans Canvas et apparaît en anglais dans cet exemple.

## 1. Ouvrir le module de destination dans Canvas

Ouvrez le cours depuis **Cours**, puis sélectionnez **Modules** dans la navigation du cours. Repérez **Répondre à un client**, qui contient déjà les pages **Lire la demande du client** et **Préparer une réponse**.

[![Menu Cours de Canvas avec l’Atelier de communication avec la clientèle](../../assets/images/standalone-proctoring/canvas/01-canvas-courses.webp)](../../assets/images/standalone-proctoring/canvas/01-canvas-courses.webp)

[![Page Modules de Canvas avec la demande du client, la préparation de la réponse et le bouton d’options](../../assets/images/standalone-proctoring/canvas/02-canvas-modules.webp)](../../assets/images/standalone-proctoring/canvas/02-canvas-modules.webp)

Ouvrez le menu à trois points du module. Si Canvas regroupe les outils sous **Applications externes…**, sélectionnez cette entrée pour afficher la liste.

[![Menu du module Canvas avec l’entrée Applications externes](../../assets/images/standalone-proctoring/canvas/02b-canvas-module-options.webp)](../../assets/images/standalone-proctoring/canvas/02b-canvas-module-options.webp)

Choisissez **Create Examina classroom**. L’administrateur Canvas peut avoir donné un autre nom à cette option. Si elle manque, demandez-lui de vérifier l’emplacement de l’outil et sa disponibilité dans le cours.

[![Menu des options du module Canvas avec l’entrée de création d’une classe Examina](../../assets/images/standalone-proctoring/canvas/03-canvas-placement.webp)](../../assets/images/standalone-proctoring/canvas/03-canvas-placement.webp)

## 2. Ouvrir Examina avec le compte autorisé

Choisissez **Ouvrir la configuration de la classe** dans la fenêtre Examina. La configuration s’ouvre dans un nouvel onglet. Laissez la fenêtre Canvas ouverte pendant la configuration.

[![Fenêtre Examina avec le bouton Ouvrir la configuration de la classe et la consigne de garder la fenêtre ouverte](../../assets/images/standalone-proctoring/canvas/04-examina-picker.webp)](../../assets/images/standalone-proctoring/canvas/04-examina-picker.webp)

[![Fenêtre Examina qui attend la fin de la configuration dans le nouvel onglet](../../assets/images/standalone-proctoring/canvas/05-examina-waiting.webp)](../../assets/images/standalone-proctoring/canvas/05-examina-waiting.webp)

Si Examina vous demande de vous connecter, utilisez le compte autorisé dans l’organisation qui détient l’inscription. Si l’accès est refusé, vérifiez le compte et l’organisation, puis relancez l’option depuis le module de destination.

[![Formulaire de connexion Examina au compte de l’organisation](../../assets/images/standalone-proctoring/canvas/05b-examina-admin-sign-in.webp)](../../assets/images/standalone-proctoring/canvas/05b-examina-admin-sign-in.webp)

## 3. Régler l’horaire, les exigences et la surveillance

Dans **Détails de la classe**, renseignez **Nom de la classe**, **Début**, **Fin** et **Fuseau horaire**. Choisissez le fuseau de la classe. Les invitations et les rapports utilisent ce fuseau.

Sous **Paramètres de la classe**, appliquez les exigences convenues pour la caméra, le partage d’écran et la vérification d’identité Rightful. Laissez vide l’adresse de l’activité externe si aucune activité distincte n’est prévue.

[![Formulaire Examina avec le nom, l’horaire, le fuseau horaire et les paramètres de la classe](../../assets/images/standalone-proctoring/canvas/06-examina-details-settings.webp)](../../assets/images/standalone-proctoring/canvas/06-examina-details-settings.webp)

Si ces sections sont disponibles, vérifiez **Règles de suivi de la participation**, **Grille d’évaluation** et **Personnel de surveillance**. Appliquez les règles de l’organisation et choisissez qui surveillera la salle dans Examina. L’accès enseignant passe par une invitation distincte. Si vous utilisez **Modèles de classe**, choisissez **Appliquer le modèle** avant de vérifier les paramètres de cette salle.

[![Formulaire Examina avec les règles de suivi, la grille et le personnel de surveillance](../../assets/images/standalone-proctoring/canvas/07-examina-review-staff.webp)](../../assets/images/standalone-proctoring/canvas/07-examina-review-staff.webp)

Choisissez **Créer la classe et ajouter le lien**. Attendez le message qui confirme que la classe est prête.

[![Formulaire Examina avec le bouton Créer la classe et ajouter le lien](../../assets/images/standalone-proctoring/canvas/08-examina-submit.webp)](../../assets/images/standalone-proctoring/canvas/08-examina-submit.webp)

[![Message Examina confirmant que la classe est prête et invitant à revenir au cours](../../assets/images/standalone-proctoring/canvas/09-examina-ready.webp)](../../assets/images/standalone-proctoring/canvas/09-examina-ready.webp)

Si Examina affiche **Relancer la configuration**, utilisez cette option dans le même onglet. Examina conserve la classe enregistrée pendant la nouvelle tentative de préparation.

[![Écran Examina avec le bouton Relancer la configuration](../../assets/images/standalone-proctoring/canvas/14-examina-retry.webp)](../../assets/images/standalone-proctoring/canvas/14-examina-retry.webp)

## 4. Vérifier l’élément ajouté et le publier dans Canvas

Revenez à l’onglet Canvas d’origine. La fenêtre renvoie le lien au module de départ. Vérifiez que le nouvel élément porte le nom prévu. S’il manque, vérifiez la fenêtre d’origine et rafraîchissez **Modules** avant de recommencer la configuration.

Utilisez la commande de publication à côté de l’élément. Confirmez la publication de l’élément, puis vérifiez que le module et le cours sont publiés et accessibles aux apprenants concernés. Par défaut, le lien de la classe ne génère aucune note.

[![Élément d’exemple non publié et sa commande de publication dans Canvas](../../assets/images/standalone-proctoring/canvas/10-canvas-unpublished.webp)](../../assets/images/standalone-proctoring/canvas/10-canvas-unpublished.webp)

[![Même élément marqué comme publié dans Canvas](../../assets/images/standalone-proctoring/canvas/11-canvas-published.webp)](../../assets/images/standalone-proctoring/canvas/11-canvas-published.webp)

## 5. Vérifier l’accès des apprenants

Dans une session de navigateur distincte, connectez-vous avec un compte d’apprenant test inscrit. Ouvrez le cours et allez dans **Modules**. Sélectionnez l’élément de la classe. Si Canvas le demande, choisissez **Ouvrir Classe Nord dans une nouvelle fenêtre**. Vérifiez ensuite le nom et l’horaire affichés dans Examina. Selon les paramètres, l’apprenant devra donner son consentement, confirmer son identité ou vérifier son appareil avant de rejoindre la classe.

Si Examina s’ouvre dans une autre langue, utilisez le sélecteur de langue au bas de la page.

[![Page Modules de Canvas vue par un apprenant inscrit, avec le lien publié](../../assets/images/standalone-proctoring/canvas/12-canvas-learner.webp)](../../assets/images/standalone-proctoring/canvas/12-canvas-learner.webp)

[![Lien publié dans le navigateur mobile d’un apprenant](../../assets/images/standalone-proctoring/canvas/13-canvas-learner-mobile.webp)](../../assets/images/standalone-proctoring/canvas/13-canvas-learner-mobile.webp)

[![Page de lancement Canvas avec Ouvrir Classe Nord dans une nouvelle fenêtre](../../assets/images/standalone-proctoring/canvas/15-canvas-learner-launch.webp)](../../assets/images/standalone-proctoring/canvas/15-canvas-learner-launch.webp)

[![Page d’entrée Examina avec le nom, l’horaire et l’étape de consentement](../../assets/images/standalone-proctoring/canvas/16-examina-learner-entry.webp)](../../assets/images/standalone-proctoring/canvas/16-examina-learner-entry.webp)

[![Page d’entrée Examina sur un navigateur mobile avec le nom de la classe et le consentement](../../assets/images/standalone-proctoring/canvas/17-examina-learner-mobile.webp)](../../assets/images/standalone-proctoring/canvas/17-examina-learner-mobile.webp)

Si l’élément manque, vérifiez la publication du cours, du module et de l’élément, l’inscription de l’apprenant et les restrictions du module. Si le lien est visible mais ouvre la mauvaise salle ou échoue, demandez à l’administrateur LMS de vérifier l’association entre le cours et l’inscription.

[Voir comment les apprenants rejoignent la classe et confirment leur identité](rightful-join-class.md).

[Définir les apprenants attendus dans chaque salle Canvas](set-room-rosters.md) · [Consulter les guides de surveillance indépendante](index.md)

[Créer une classe directement dans Examina](create-first-class.md).
