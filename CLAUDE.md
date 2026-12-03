# App School of Champions

Web app des abonnés School of Champions (programme d'haltérophilie mensuel de Powercamp). Hébergée sur Netlify, données dans Supabase, code sur GitHub.

## Ce que fait l'app

- Chaque mois, un nouveau bloc de programme (de 3 à 6 séances par semaine), le même contenu que le PDF du mois.
- Accès par code, calcul des charges à partir des RM de chaque athlète.
- Onglet Groupe : événements (ex. « Max du 31 décembre ») avec inscriptions et mur des maxs.

## Tâche mensuelle : ajouter le bloc du mois

Je te donne le programme du mois (PDF ou Google Sheet). Tu :
1. ajoutes le nouveau bloc dans l'app, avec le même découpage semaines / jours / exercices / prescriptions que le PDF ;
2. mets à jour le code d'accès du mois si je t'en donne un nouveau ;
3. vérifies que les charges se calculent bien à partir des RM ;
4. me montres le résultat en local avant toute mise en ligne.

## Règles

- Rien ne part en ligne sans mon accord : pas de déploiement Netlify, pas de push sur la branche principale, pas de modification des données Supabase de production sans que je dise « go ».
- Avant de modifier la base Supabase (tables, colonnes, données), explique-moi ce qui change et attends mon accord. Ne supprime jamais de données d'athlètes.
- Travaille sur une branche Git à part pour chaque changement, et fais un commit à chaque étape qui marche.
- Fais-moi d'abord un plan court, puis avance par petites étapes testées.
- Vocabulaire d'haltérophilie : arraché, épaulé-jeté, épaulé, jeté, squat avant, squat arrière, arraché suspension, jeté force, des plots, point de puissance. Les athlètes sont vouvoyés dans les consignes du programme.
- Charte : blanc dominant, bleu marine #003366, gris pour les textes secondaires, titres en Barlow Condensed, texte en Inter. Pas de doré.
- Réponds-moi toujours en français, simplement, sans jargon.
