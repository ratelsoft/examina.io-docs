---
title: "Animer un cours dans BigBlueButton"
description: "Ouvrez votre invitation privée ou votre salle, vérifiez votre microphone et votre caméra, puis animez le cours et utilisez le clavardage."
translation_source: user-guides/standalone-proctoring/instructor-run-class.md
translation_source_sha256: 24c567dadc3950f71490b6437c55f78d55bb155d6e3ba4a50d8309866875962d
---

# Animer un cours dans BigBlueButton

Suivez ce guide si l’organisateur vous a invité à enseigner ou si vous êtes responsable de la session dans Examina. Avant le cours, vérifiez l’intitulé du cours, votre rôle et les personnes chargées de la surveillance et de la clôture. Sélectionnez une capture d’écran d’Examina pour l’agrandir. Les captures d’Examina proviennent d’un essai local avec des salles et des personnes fictives.

Les exemples BigBlueButton montrent l’atelier fictif sur la communication avec les clients dans une salle d’essai. Les portraits des caméras sont générés par IA. Votre hébergeur peut disposer les commandes autrement.

## 1. Accéder à la salle en tant qu’enseignant

### Utiliser une invitation privée d’enseignant

Dans le courriel du cours, choisissez **Ouvrir l’invitation d’enseignant**. L’organisateur peut aussi vous transmettre directement le lien privé. Utilisez le lien d’origine et gardez-le confidentiel, tout comme le fichier de calendrier. Le lien donne accès à cette salle jusqu’à la fin de la session.

[![Aperçu du courriel d’invitation avec l’horaire et le bouton pour ouvrir l’invitation d’enseignant](../../assets/images/standalone-proctoring/instructor/01-private-invitation.webp)](../../assets/images/standalone-proctoring/instructor/01-private-invitation.webp)

Vérifiez votre nom, l’intitulé du cours et l’horaire. En cas d’erreur, communiquez avec l’organisateur avant d’entrer. Si la session n’est pas encore ouverte, laissez la page affichée. Elle s’actualise automatiquement.

[![Invitation pour la Classe Nord avant l’ouverture, avec le bouton de connexion désactivé](../../assets/images/standalone-proctoring/instructor/02-invitation-waiting.webp)](../../assets/images/standalone-proctoring/instructor/02-invitation-waiting.webp)

Lorsque la salle est prête, choisissez **Rejoindre la salle**.

[![Invitation pour la Classe Nord avec le bouton d’accès à la salle activé](../../assets/images/standalone-proctoring/instructor/03-invitation-ready.webp)](../../assets/images/standalone-proctoring/instructor/03-invitation-ready.webp)

Examina indique brièvement que la salle s’ouvre, puis vous dirige vers BigBlueButton. Si BigBlueButton affiche **Join from browser** (rejoindre depuis le navigateur), choisissez cette option et passez dans la fenêtre qui s’ouvre. Certaines configurations ouvrent directement la salle.

[![Examina affiche l’ouverture de la salle après la sélection du bouton d’accès](../../assets/images/standalone-proctoring/instructor/04-opening-classroom.webp)](../../assets/images/standalone-proctoring/instructor/04-opening-classroom.webp)

Si la connexion échoue, attendez un instant et réessayez lorsque le bouton redevient actif. Si le lien est invalide, expiré ou révoqué, ou si la session est terminée, demandez à l’organisateur de vérifier l’accès et l’horaire. Si votre organisation bloque les téléphones, rouvrez le lien d’origine sur un ordinateur ou une tablette.

[![Invitation d’enseignant affichant une erreur d’accès à la salle](../../assets/images/standalone-proctoring/instructor/05-join-unavailable.webp)](../../assets/images/standalone-proctoring/instructor/05-join-unavailable.webp)
[![Lien d’enseignant invalide avec le bouton d’accès désactivé](../../assets/images/standalone-proctoring/instructor/06-private-link-invalid.webp)](../../assets/images/standalone-proctoring/instructor/06-private-link-invalid.webp)
[![Accès bloqué sur téléphone, avec l’indication de rouvrir le lien sur un ordinateur ou une tablette](../../assets/images/standalone-proctoring/instructor/07-phone-blocked.webp)](../../assets/images/standalone-proctoring/instructor/07-phone-blocked.webp)

### Ouvrir la salle depuis votre compte membre du personnel

Si vous êtes responsable de la session dans Examina, suivez le guide [Configurer son compte membre du personnel et ouvrir la salle](instructor-staff-access.md). Utilisez le compte auquel appartient la session. Si vous avez été affecté à la surveillance, demandez à l’organisateur de confirmer votre rôle d’enseignant ou de vous fournir une invitation privée.

## 2. Vérifier le microphone et la caméra

Dans BigBlueButton, rejoignez l’audio avec votre microphone et accordez l’autorisation au navigateur si elle vous est demandée. Dans les réglages audio, sélectionnez votre microphone et vos haut-parleurs. Si un test audio s’affiche, parlez et vérifiez que vous entendez le son du test. Vérifiez que le micro est activé lorsque vous prenez la parole. Rouvrez les réglages audio si vous avez choisi le mauvais périphérique.

[![Réglages audio BigBlueButton avec les options de microphone et de haut-parleur](../../assets/images/standalone-proctoring/classroom-provider/01-audio-settings.webp)](../../assets/images/standalone-proctoring/classroom-provider/01-audio-settings.webp)

Choisissez **Share webcam** (partager la webcam). Autorisez l’accès si le navigateur le demande, sélectionnez la caméra voulue et vérifiez l’aperçu avant de démarrer. Vérifiez que votre vidéo apparaît dans la salle. Si les commandes restent indisponibles, vérifiez les autorisations du site BigBlueButton dans le navigateur et reconnectez-vous si nécessaire.

[![Aperçu de la caméra avec le portrait fictif d’une enseignante](../../assets/images/standalone-proctoring/classroom-provider/02-camera-preview.webp)](../../assets/images/standalone-proctoring/classroom-provider/02-camera-preview.webp)

[![Atelier dans la salle en direct avec des vignettes vidéo d’exemple](../../assets/images/standalone-proctoring/classroom-provider/03-room.webp)](../../assets/images/standalone-proctoring/classroom-provider/03-room.webp)

Le navigateur peut afficher sa propre demande d’accès à la caméra ou au microphone. Suivez les consignes du navigateur que vous utilisez. [Instructions BigBlueButton pour vérifier l’audio et la caméra](https://docs.bigbluebutton.org/testing/release-testing/#audio)

## 3. Ouvrir les commandes de présentation

Vérifiez l’intitulé de la salle dans BigBlueButton. Sur l’hébergeur vérifié, le parcours était **Media Area**, puis **Slides**, puis le sélecteur de fichiers. Sélectionnez le PDF prévu. Si l’interface le demande après le chargement, sélectionnez la présentation et partagez-la. Vérifiez que la bonne diapositive apparaît avant de commencer. Si les commandes sont absentes, demandez à l’organisateur de confirmer votre accès et vérifiez qui contrôle actuellement la présentation.

[![Menu des actions avec l’option de présentation](../../assets/images/standalone-proctoring/classroom-provider/04-media-area.webp)](../../assets/images/standalone-proctoring/classroom-provider/04-media-area.webp)

[![PDF de l’atelier sélectionné dans la gestion des présentations](../../assets/images/standalone-proctoring/classroom-provider/05-slides.webp)](../../assets/images/standalone-proctoring/classroom-provider/05-slides.webp)

[![Diapositive d’étude de cas de l’atelier affichée dans la salle](../../assets/images/standalone-proctoring/classroom-provider/17-presentation-live.webp)](../../assets/images/standalone-proctoring/classroom-provider/17-presentation-live.webp)

## 4. Choisir le bon canal de clavardage

- **Annonce au groupe.** Ouvrez **Public Chat** dans la salle principale, vérifiez l’intitulé de la salle, puis publiez l’annonce. Vérifiez qu’elle apparaît dans le fil public.

[![Clavardage public avec un rappel de lire le dossier du client](../../assets/images/standalone-proctoring/classroom-provider/06-public-chat.webp)](../../assets/images/standalone-proctoring/classroom-provider/06-public-chat.webp)

- **Réponse privée à une personne.** Ouvrez la liste des participants, sélectionnez la personne et lancez un clavardage privé. Vérifiez le nom au-dessus de la conversation avant de répondre. Les réponses apparaissent dans ce fil privé.

[![Commandes d’un participant pour lancer un clavardage privé](../../assets/images/standalone-proctoring/classroom-provider/15-participant-options.webp)](../../assets/images/standalone-proctoring/classroom-provider/15-participant-options.webp)

[![Conversation privée et destinataire sélectionné](../../assets/images/standalone-proctoring/classroom-provider/16-private-chat.webp)](../../assets/images/standalone-proctoring/classroom-provider/16-private-chat.webp)

- **Coordination de la surveillance.** Si elle est disponible, ouvrez la galerie d’applications de la salle et choisissez **Messages aux surveillants**. Suivez le lien vers le canal du personnel dans Examina. Ce canal est destiné à l’enseignant et aux surveillants affectés à la salle. En cas de problème d’accès, vérifiez la salle et votre rôle, puis utilisez au besoin le canal convenu avec l’équipe.

[![Canal des surveillants dans Examina avec un fil vide et le champ de rédaction](../../assets/images/standalone-proctoring/instructor/19-staff-channel-empty.webp)](../../assets/images/standalone-proctoring/instructor/19-staff-channel-empty.webp)
[![Canal des surveillants avec une question fictive sur les sous-groupes et une réponse non envoyée](../../assets/images/standalone-proctoring/instructor/20-staff-channel-thread.webp)](../../assets/images/standalone-proctoring/instructor/20-staff-channel-thread.webp)
[![Canal des surveillants dans Examina affichant une erreur d’accès](../../assets/images/standalone-proctoring/instructor/21-staff-channel-unavailable.webp)](../../assets/images/standalone-proctoring/instructor/21-staff-channel-unavailable.webp)

Le canal du personnel Examina s’ouvre à partir d’une application de la salle si votre hébergeur l’a activée.

## 5. Passer au travail en groupe ou passer le relais

Pour le travail en petits groupes, suivez le guide [Animer des sous-groupes et revenir dans la salle principale](instructor-breakout-rooms.md). Si une autre personne prend le relais, vérifiez qu’elle se trouve dans la salle principale et qu’elle contrôle la présentation avant de partir. Dans le menu de BigBlueButton, choisissez l’option permettant de quitter si le cours doit continuer. Mettez fin à la réunion pour tout le monde à l’heure convenue avec l’organisateur.

[![Menu pour quitter la séance ou la terminer pour tout le monde](../../assets/images/standalone-proctoring/classroom-provider/08-leave.webp)](../../assets/images/standalone-proctoring/classroom-provider/08-leave.webp)

Après avoir transmis les commandes de présentation, assurez-vous que l’autre enseignant peut gérer les diapositives avant de quitter la salle. [Instructions BigBlueButton pour transférer la présentation](https://docs.bigbluebutton.org/testing/release-testing/#make-viewer-a-presenter-automated)

[Guides de surveillance autonome](index.md)
