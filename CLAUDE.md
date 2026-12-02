# Déjeuner Secret Santa LPB

Site d'un déjeuner entre amis (groupe WhatsApp « LPB #10 »), le dimanche 6 décembre 2026. Créé le 01-02/12/2026.

- En ligne : https://rodrigue-sch.github.io/dej-lpb/ (GitHub Pages, branche `main`, racine). Copie de secours sur Claude : https://claude.ai/artifact/GUYHEsuuMHFXWb5mRhAgkc (sans mémoire partagée pour les amis).
- Tout est dans `index.html` (une seule page, sans dépendance). Fichiers : `photos/` (16 photos de groupe + `hote.jpg`), `voix/` (voix d'homme : voix « Thomas » du Mac, `say` + `afconvert`), `sons/fahhh.mp3` (meme TikTok, sounds.myinstantplay.com), `musique/` (7 morceaux de la radio).

## Mémoire partagée

- Firebase Realtime Database de Rodrigue (projet `dej-lpb`, europe-west1, forfait Spark gratuit), adresse dans `DB_URL` de `index.html`. Règles : seule la branche `lpb` est ouverte, lecture pour tous, écriture jusqu'au 15/01/2027 puis verrouillée. `DB_URL` vide = « mode essai ».
- API REST, pas de SDK. Chaque action écrit à sa propre adresse (`lpb/claims/<plat>~<prénom>`, `lpb/votes/<prénom>`, etc.) : deux personnes qui cliquent en même temps ne s'écrasent pas. Les actions attendent dans `localStorage` (`lpb-ops`) tant qu'elles ne sont pas envoyées.
- Ce qui vient de la base est écrit par n'importe quel visiteur : tout passe par `fromRemote()` (champs simples, textes coupés) et s'affiche échappé.

- Retirer (02/12/2026) : bouton « Retirer » en deux appuis (« Confirmer ? ») sur chaque plat, idée, cadeau et dépense. Un plat du menu de base retiré va dans `lpb/hidden` (avec « Remettre ») et ses preneurs sont effacés. Plus de case € dans le menu : chacun note ce qu'il a payé dans « Les comptes ».

## Règles

- **Ne jamais nommer l'app d'où vient la musique**, ni dans le site ni dans le code : les morceaux gardent leurs titres neutres (même règle que la « Night radio » de Secrets GTA 6).
- Dépôt **public** (choix de Rodrigue du 02/12/2026, GitHub Pages gratuit) : photos et prénoms visibles par qui trouve le dépôt. Page en `noindex`.
- La photo « contre le mur dans la rue » est volontairement écartée.
- Le son ne démarre qu'après un clic (« Appuie pour entrer ») : les navigateurs l'imposent. La musique part quand l'hôte a fini de parler.
