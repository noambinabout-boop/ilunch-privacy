 # Politique de confidentialité — ILunch
  Dernière mise à jour : 7 juin 2026

  ILunch ("l'application") est une application mobile de gestion de recettes. Cette politique explique quelles données sont collectées, comment elles sont utilisées et avec qui elles sont partagées.

  ## 1. Éditeur
  Nom : Noam Binabout
  Contact : contact.ilunch@gmail.com

  ## 2. Données collectées

  ### Données stockées localement sur votre appareil
  Toutes les données suivantes sont stockées uniquement sur votre téléphone, dans la base de données locale de l'application. Elles ne sont envoyées à aucun serveur sauf indication contraire :

  - Recettes que vous créez ou importez (titre, ingrédients, étapes)
  - Photos de vos recettes (prises avec la caméra ou sélectionnées dans la galerie)
  - Îles thématiques personnalisées (nom, couleur, forme, symbole)
  - Planning de la semaine et liste de courses
  - Historique des recettes cuisinées (streaks, badges, progression)

  ### Accès demandés
  - **Caméra** : pour prendre en photo vos recettes.
  - **Galerie photos** : pour choisir une photo existante comme illustration de recette.
  - **Share Sheet (partage d'URL)** : pour recevoir des liens TikTok/Instagram partagés depuis d'autres applications.

  Les photos servant d'illustration restent sur votre appareil. Seule exception : si vous utilisez la fonction « importer une recette depuis une photo », la photo concernée est envoyée pour analyse (voir section 3).

  ## 3. Données envoyées à des services tiers

  ### Extraction de recettes depuis une URL
  Lorsque vous importez une recette depuis une URL TikTok ou Instagram, les données suivantes sont envoyées à notre serveur (hébergé sur Railway) :

  - L'URL que vous partagez
  - Les métadonnées publiques de la vidéo (titre, description, auteur, miniature)

  Pour réaliser l'extraction, notre serveur fait appel à des prestataires techniques : récupération des métadonnées publiques de la vidéo (SociaVault pour TikTok, Apify pour Instagram), transcription de l'audio de la
  vidéo (Groq / Whisper), et analyse du contenu pour en extraire la recette (OpenAI). Seuls l'URL et le contenu public de la vidéo transitent par ces services — jamais votre identité.

  ### Extraction de recettes depuis une photo
  Si vous utilisez la fonction d'import par photo, la photo que vous choisissez est envoyée à notre serveur puis à l'API OpenAI pour en extraire la recette. Elle est traitée puis supprimée : ni notre serveur ni OpenAI ne
  la conservent durablement. La recette extraite est renvoyée sur votre appareil et stockée localement.

  ### Recherche d'idées (« Demander à Loulou »)
  Lorsque vous utilisez la recherche par envie, le texte de votre recherche et la liste de vos recettes (titres et ingrédients) sont envoyés à notre serveur puis à OpenAI pour trouver les meilleures correspondances. Ces
  données ne sont pas conservées.

  Les extractions en cours sont conservées temporairement sur notre serveur (7 jours maximum) puis supprimées automatiquement.

  OpenAI traite ces données selon sa propre politique de confidentialité : https://openai.com/policies/privacy-policy

  ### Rapports d'erreur (Sentry)
  Pour améliorer la stabilité de l'application, des rapports d'erreur anonymes sont envoyés au service Sentry en cas de plantage : type d'erreur, modèle d'appareil, version de l'application. Ces rapports ne contiennent
  ni vos recettes, ni vos photos, ni aucune donnée permettant de vous identifier (la collecte d'adresse IP est désactivée).

  ## 4. Données non collectées
  ILunch ne collecte pas :

  - Votre nom, email, ou identifiant
  - Votre localisation
  - Vos contacts
  - Des données de navigation ou de publicité
  - Des cookies ou trackers

  ILunch n'utilise pas :

  - De système d'analyse comportementale (Google Analytics, etc.)
  - De publicité
  - De réseau social intégré

  ## 5. Partage avec des tiers
  Aucune donnée n'est partagée ou vendue à des tiers, à l'exception des envois techniques décrits à la section 3 (extraction et rapports d'erreur).

  ## 6. Conservation des données
  Vos données sont conservées sur votre appareil tant que vous n'avez pas désinstallé l'application. La désinstallation supprime définitivement toutes les données locales. Côté serveur, les extractions en cours sont
  automatiquement supprimées après 7 jours au maximum.

  ## 7. Vos droits
  Vous pouvez à tout moment :

  - Supprimer n'importe quelle recette, île ou photo depuis l'application
  - Désinstaller l'application pour supprimer toutes vos données

  Pour toute question, contactez : contact.ilunch@gmail.com

  ## 8. Modifications
  Cette politique peut être mise à jour. La date en haut du document reflète la dernière modification.
