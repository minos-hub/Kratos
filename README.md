# KRATOS 1.0
Application web statique, sans dépendances ni serveur de données.

## Publication depuis Windows
1. Décompresser le ZIP. Créer un dépôt GitHub (public pour GitHub Pages gratuit).
2. Déposer les fichiers du dossier à la racine du dépôt, puis valider les changements.
3. Settings > Pages > Deploy from a branch > main / root > Save.
4. Ouvrir l'adresse HTTPS fournie par Pages dans Safari sur iPhone. Partager > Sur l'écran d'accueil.
5. Ouvrir une première fois en ligne pour mettre les fichiers en cache.

## Développement
`python -m http.server 8000` dans le dossier, puis http://localhost:8000 sur le PC. Modifier app.js (logique), index.html (interface), manifest.json (installation), sw.js (cache). Incrémenter la version du cache lors des mises à jour. Les données sont locales au navigateur et à l'origine HTTPS : exporter avant de changer d'adresse ou de supprimer l'application. Import/export dans Coach. Aucun historique des prototypes ChatGPT n'est automatiquement transféré.

## Limites
Le chrono utilise une échéance absolue et demande le maintien de l'écran allumé lorsque disponible. iOS peut suspendre les scripts et les sons en arrière-plan ; les signaux écran verrouillé ne sont pas garantis. Le coach est un système de règles, pas un LLM. Pas de synchronisation cloud ni Apple Santé. Les charges sont à renseigner, par haltère pour les haltères. Vérifier les séries proposées dans le bilan avant enregistrement. Le stockage local peut être effacé par le système. Aucun test sur iPhone physique effectué.
