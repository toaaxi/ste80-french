# STE80 French

[![Contrôles](https://github.com/toaaxi/ste80-french/actions/workflows/controles.yml/badge.svg)](https://github.com/toaaxi/ste80-french/actions/workflows/controles.yml)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![TikTok @sam.aion](https://img.shields.io/badge/TikTok-%40sam.aion-black.svg)](https://www.tiktok.com/@sam.aion)

> Créé par **Sam AION**. Astuces Claude Code et vibe coding en vidéo sur TikTok : **[@sam.aion](https://www.tiktok.com/@sam.aion)**.

**Règles de français simple pour Claude Code** : un style de sortie (output style) et un bloc pour `CLAUDE.md`. Langage clair, phrases courtes, rédaction technique en français. Option TDAH incluse.

Des règles pour que Claude Code écrive en français simple. Elles s'inspirent d'ASD-STE100 à 80 %. ASD-STE100 (ASD Simplified Technical English) est une norme d'anglais technique simplifié.

ASD-STE100 est une langue contrôlée. Elle sert aux manuels de maintenance des avions. « 80 % » veut dire : on garde l'esprit de la norme, pas tout son détail. Ce dépôt n'est **pas conforme** à ASD-STE100. Il ne contient aucun extrait de son dictionnaire, qui est protégé.

## Ce que ça change
- **Avant** : « Il est important de noter que la vérification du fichier devrait être effectuée avant l'envoi ; sinon, des erreurs pourraient survenir. »
- **Après** : « Il vaut mieux vérifier le fichier avant l'envoi. Sinon, des erreurs peuvent survenir. »

La recommandation reste une recommandation, et le risque reste un risque : seule la forme change.

Les règles tiennent en 14 points : phrases courtes, une idée par phrase, voix active, temps simples, aucun mot creux. Elles gardent chaque fait, chaque nombre et chaque nuance.

## Deux variantes

| Fichier | Pour qui | Contenu |
|---|---|---|
| `ste80.md` | tout le monde | la langue seule (14 règles) |
| `ste80_adhd.md` | lecteur qui décroche sur la prose (TDAH) | la langue + une mise en page : action d'abord, bloc Langage, lecture en Z, 4 pastilles d'état, une seule prochaine étape |

Le fichier `ste80.md` suffit seul. Le fichier `ste80_adhd.md` est une option en plus. Il aide les lecteurs TDAH (trouble du déficit de l'attention avec ou sans hyperactivité). Choisir **une** variante : `ste80_adhd.md` contient déjà `ste80.md`.

## Installation dans Claude Code

### Option A : style de sortie (output style)
1. Copier le fichier choisi dans `~/.claude/output-styles/` (tous les projets) ou dans `.claude/output-styles/` (un seul projet). Sous Windows, `~` est le dossier du profil utilisateur.
2. Choisir le style dans Claude Code : `/config`, puis « Output style ». Ou ajouter `"outputStyle": "STE80"` (ou `"STE80 ADHD"`) dans `settings.json`.
3. Ouvrir une nouvelle session.

L'en-tête `keep-coding-instructions: true` garde les consignes de code par défaut de Claude Code.

### Option B : fichier CLAUDE.md
1. Copier le texte du fichier, **sans** l'en-tête entre les lignes `---`.
2. Le coller à la fin de `~/.claude/CLAUDE.md` (toutes les sessions) ou du `CLAUDE.md` du projet.
3. Ouvrir une nouvelle session.

L'option B laisse libre le choix du style de sortie. Elle convient pour garder STE80 dans toutes les sessions, avec un autre style pour la forme.

### Désactiver
- **Une fois** : demander explicitement un autre registre (« écris en style soutenu »). Les règles prévoient cette exception.
- **Pour de bon** : revenir au style « Default » (option A) ou retirer le bloc collé (option B).

## Limites
- Écrit pour le français. Pour l'anglais, voir les dépôts cités plus bas.
- Le code, les commandes et les citations mot pour mot ne sont pas réécrits.
- Les règles guident le modèle. Aucun outil ne les contrôle mot à mot.

## Crédits
Sam AION a réécrit ces règles en français, avec ses propres mots. Idées reprises de trois dépôts sous licence MIT :
- [Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) : la structure « 80 % » et la règle « ne pas redire ».
- [AminBlg/SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) : les règles de réponse (ne jamais raccourcir un avertissement).
- [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) : la fidélité (garder la nuance, clair avant court).

ASD-STE100 est une norme et une marque d'ASD (AeroSpace and Defence Industries Association of Europe). Ce projet n'a aucun lien avec ASD.

## Licence
MIT, voir `LICENSE`. La licence demande de garder la ligne de copyright (« Sam AION ») dans toute copie ou reprise de ces fichiers.

## Auteur
**Sam AION**. Vidéos sur TikTok : [@sam.aion](https://www.tiktok.com/@sam.aion).

Ces règles te servent ? Cite **@sam.aion** quand tu les partages, dans un post, une vidéo ou un dépôt. C'est le meilleur merci, et ça aide d'autres personnes à les trouver.
