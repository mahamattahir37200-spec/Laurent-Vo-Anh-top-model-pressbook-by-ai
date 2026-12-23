# Laurent-Vo-Anh-top-model-pressbook-by-ai — copie de Mahamat

## À quoi correspond ce code
Six fichiers HTML autonomes du **pressbook photo** de Laurent : à partir d'une photo de soi, l'IA analyse le visage et génère 120 photos en 9 univers (Mode, Art, Cinéma, Musique, Sports, Peinture…), visage préservé via l'image de référence transmise à Agnes (mode image+strength, bascule automatique si non supporté), cadrages variés selon l'artiste. La version « Pressbook Créatif Auto-Évolutif » (`deepseek_html_20261014_d858dd (2).html`) ajoute : mode avatar décrit en texte, onglets personnalisés (20 variations prioritaires à partir d'un prompt optimisé par l'IA), base de connaissances persistante pour ne jamais refaire la même image, et relance automatique d'une nouvelle ronde de 120 quand la première finit. Sessions exportables/importables.

On s'en sert ainsi : 1) ouvrir la version auto-évolutive dans le navigateur ; 2) coller ses clés Agnes et « Valider et enregistrer » ; 3) choisir « Ma propre image » ou « Mon avatar », ajouter sa photo visage bien visible ; 4) éventuellement ajouter un onglet personnalisé ; 5) cliquer « Lancer le pressbook » et laisser tourner (boutons Arrêter / Reprendre).

Clés API : Agnes uniquement (`apihub.agnes-ai.com/v1`, `agnes-2.5-flash` texte, `agnes-image-2.1-flash` image). Limites visibles : 120 images par ronde, très gourmand en quota, visage parfois déformé selon les styles, six versions proches sans référence claire.

Utilité pour Mahamat : utile pour son image personnelle (photos de profil, visuels TikTok manettes sans visage réel si mode avatar), et la mécanique « onglets personnalisés + anti-répétition » est réutilisable dans Vitrine IA pour générer des packs variés par commerce ; mais lancer 120 images d'un coup n'est pas prioritaire.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/Laurent-Vo-Anh-top-model-pressbook-by-ai
- Lien source : https://github.com/laurentvoanhofficiel-jpg/Laurent-Vo-Anh-top-model-pressbook-by-ai
- Copie prévue : https://github.com/mahamattahir37200-spec/Laurent-Vo-Anh-top-model-pressbook-by-ai
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Vidéos et visuels pour vitrine ia commerces de tours et contenu manettes sans visage.
