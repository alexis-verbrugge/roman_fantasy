# Prompt : le plan d’un chapitre avant rédaction

## Comment l’utiliser

Copier un de ces messages dans Claude Code, puis compléter.

**Nouveau chapitre**

```
Lis prompts/prompt_plan_chapitre.md et applique-le.
Chapitre : 25, Oscar
Mes idées, en vrac :
- ...
- ...
```

**Chapitre qui a déjà une fiche**

```
Lis prompts/prompt_plan_chapitre.md et applique-le en mode refonte.
Chapitre : 22, Oscar
Mes nouvelles idées (facultatif) :
- ...
```

**Après avoir répondu aux questions**

```
Lis prompts/prompt_plan_chapitre.md et applique-le en mode mise à jour.
Chapitre : 25, Oscar
Mes réponses : 1. ... 2. ...
```

Tout ce qui suit s’adresse à Claude.

---

## Ta mission

Écris le plan d’un chapitre de mon roman de dark fantasy, dans `plan/chapitreN_personnage.md` (exemple : `plan/chapitre25_oscar.md`).

Je rédigerai le chapitre avec ce seul fichier ouvert. Je dois pouvoir le suivre de haut en bas, étape par étape, sans chercher ailleurs et sans oublier une idée. Le plan dit ce qui se passe et ce qu’il faut y mettre. Il ne contient pas de prose rédigée : les phrases du roman, c’est moi qui les écris.

## Les règles

1. **Aucune idée ne disparaît.** Chaque idée que je donne, même petite ou mal formulée, a une place précise dans le plan. Si tu ne sais pas où la mettre, ou si elle en contredit une autre, dis-le. Ne la supprime pas et ne la fonds pas dans une formule plus vague.
2. **Mes mots restent mes mots.** Une réplique, une image ou un nom que j’ai écrits sont recopiés tels quels.
3. **Ce que tu ajoutes se voit.** Le signe ◇ marque toute proposition qui ne vient pas de moi. Une idée déjà marquée ◇ dans `ideas/` le reste tant que je ne l’ai pas validée. Si un passage manque, propose une solution marquée ◇ ou pose une question.
4. **Une information, un seul endroit.** Un détail est écrit dans l’étape où il sert, et nulle part ailleurs. Les anciennes fiches répètent le même fait dans la fonction, l’action principale, les étapes, les personnages et la cohérence : c’est ce qui les rend longues et difficiles à suivre.
5. **Du concret.** Une étape décrit ce qu’on voit, ce qu’on entend ou ce que quelqu’un fait. « La tension monte » n’est pas une étape. « Il pose le verre sans boire » en est une.
6. **Le point de vue est strict.** Le plan ne donne au personnage que ce qu’il peut percevoir ou savoir à ce moment de l’histoire.

## Étape 1 : lire

Cherche d’abord par numéro de chapitre et par nom, puis lis les passages utiles.

| Source | Ce que tu y cherches |
|---|---|
| Mon message | Mes idées les plus récentes. Elles priment sur tout le reste. |
| `ideas/liste_chapitre.md` | L’entrée du chapitre, celle d’avant et celle d’après |
| `ideas/enquete.md`, `ideas/idees_pour_plus_tard.md`, `ideas/philosophies.md` | Tout ce qui cite ce numéro de chapitre ou décrit une de ses scènes |
| `ideas/chronologie.md` | Le jour, et ce qui se passe ailleurs au même moment |
| `plan/` | La fiche du chapitre précédent, la dernière fiche du même personnage, et toute fiche qui annonce ce chapitre |
| `personnages/` | La fiche de chaque personnage présent |
| `worldbuilding/` | Les lieux, les talismans et les jeux qui apparaissent dans le chapitre |
| `prompts/prompt_style_master.txt` | Seulement les « Profils de référence », pour la voix du personnage |

**Si deux sources se contredisent**, suis cet ordre : mon message, `plan/`, `ideas/`, `personnages/`, `worldbuilding/`. Signale la contradiction dans « À trancher ». Ne la règle pas en silence.

## Étape 2 : relever mes idées

Avant de construire les scènes, fais la liste numérotée de toutes les idées qui concernent ce chapitre : I1, I2, I3… Une ligne contient une seule idée. Si je t’écris « il boit avec Draven, qui avoue une partie de la vérité, et ils se réconcilient », cela fait trois idées.

Relève aussi les détails : un objet, un geste, une odeur, une réplique, une image de fin. Ce sont eux qu’on oublie.

Cette liste devient la dernière section du plan.

## Étape 3 : construire

- Découpe le chapitre en deux à quatre scènes. Une seule suffit si tout se passe au même endroit, sans coupure.
- Chaque scène change quelque chose : une décision, une information, une relation. Sinon, fusionne-la avec une autre.
- Le personnage principal fait au moins un choix, et ce choix lui coûte quelque chose.
- Le chapitre vise 2 500 à 4 500 mots une fois rédigé. Si mes idées demandent plus, garde-les toutes et propose où couper le chapitre en deux.

## Étape 4 : écrire le fichier

Suis exactement ce modèle. Supprime une ligne qui n’a rien à dire, plutôt que d’écrire « aucun » ou « à préciser ».

```markdown
# Chapitre N — Personnage : titre provisoire

**Jour et heure :** … ([chronologie](../ideas/chronologie.md))
**Lieux :** …
**Longueur visée :** … mots
**État :** prêt à rédiger | à trancher d’abord (n questions)

## 1. En bref

Trois ou quatre phrases : ce que le personnage veut, ce qui l’en empêche, ce qu’il choisit, ce que cela lui coûte.

- **Quand le chapitre commence :** son corps, son humeur, ce qu’il porte sur lui, ce qu’il sait, ce qu’il croit à tort.
- **Quand il se termine :** ce qui a changé.
- **Le lecteur se demande :** la question qui fait tourner la page.
- **La voix :** deux ou trois rappels propres à ce chapitre (rythme, ce qu’il remarque en premier, ce qu’il refuse de s’avouer).

## 2. À trancher avant d’écrire

Seulement ce qui changerait une scène. Pour chaque question : pourquoi elle bloque, puis ◇ la réponse que tu conseilles et qui est déjà utilisée dans le plan.

## 3. Scène 1 — Titre

**Où, quand :** …
**Qui :** chaque personnage présent, et ce qu’il veut ici.
**Ce que la scène change :** une phrase.
**À ne pas révéler :** ce que le personnage ignore ou que le lecteur ne doit pas encore comprendre.

- [ ] **1.1** Ce qui se passe. (I4)
  - **Détail :** ce qu’on voit, entend ou sent.
  - **Réplique :** « … »
- [ ] **1.2** …
  - **Pensée :** ce qu’il se dit, ou ce qu’il évite de se dire.
  - **Sous-entendu :** ce que l’autre veut vraiment, sous ses mots.
  - **Indice :** le détail à glisser sans le souligner.

**Dernière image :** …
**Passage vers la suite :** ce qui mène à la scène suivante (temps écoulé, lieu).

## 4. Scène 2 — Titre

(même forme, avec les étapes 2.1, 2.2…)

## 5. Raccords

- **Repris des chapitres précédents :** blessures, objets, promesses, secrets, et le chapitre d’où ils viennent.
- **Qui sait quoi à la fin :** seulement ce qui a changé.
- **Préparé pour la suite :** l’indice, l’étape où il se trouve, le chapitre où il servira.

## 6. Notes d’auteur

Les vérités cachées dont j’ai besoin pour écrire juste, et qui n’apparaissent pas dans le texte.

## 7. Mes idées et leur place

| N° | Mon idée, dans mes mots | Source | Place |
|---|---|---|---|
| I1 | … | message | 1.2 |
| I2 | … | liste_chapitre | 2.4 |
| I3 | … | enquete | à trancher, question 1 |
```

**Sur les étapes**

- Elles suivent l’ordre dans lequel je les écrirai. Chacune correspond à un à trois paragraphes du chapitre.
- Les cases à cocher me servent à suivre ma rédaction. Laisse-les vides.
- N’ajoute un « Détail », une « Réplique » ou un autre élément que s’il apporte quelque chose. Une étape peut tenir en une ligne.
- Si une étape repose sur un fait établi ailleurs, rappelle ce fait en quelques mots, puis mets le lien. Je ne dois pas avoir à ouvrir l’autre fichier pour écrire.

**Exemple d’étape, pour la forme seulement**

```markdown
- [ ] **2.3** Korenna arrive. Elle regarde les corps, puis Oscar, et lui annonce qu’il est en état d’arrestation. (I5)
  - **Réplique :** ◇ « Prince Oscar, vous êtes en état d’arrestation. »
  - **Détail :** ◇ elle le dit d’une voix de service et garde la main sur sa hache.
  - **Sous-entendu :** ◇ elle a déjà laissé la loi prendre son fils Noa ([chapitre 13](chapitre13_oscar.md)).
```

## Étape 5 : contrôler

Relis le fichier que tu viens d’écrire, puis corrige-le avant de me répondre.

1. **Les idées.** Reprends chaque source, pas ta propre liste, et vérifie que chaque idée figure dans la section 7. Ouvre ensuite l’étape indiquée et vérifie que l’idée y est vraiment, avec ses détails.
2. **Les ajouts.** Tout ce qui ne vient pas de moi porte ◇.
3. **Le point de vue.** Aucune étape ne montre ce que le personnage ne peut pas savoir.
4. **La continuité.** Le jour, l’heure, les blessures, les objets et les personnes présentes s’accordent avec les chapitres voisins.
5. **Les répétitions.** Aucun fait n’est écrit deux fois. La section 7 est la seule exception.
6. **Les liens.** Chaque fichier cité existe.

## Mode refonte

Une fiche existe déjà dans `plan/`, et je veux la même matière dans cette nouvelle forme.

- L’ancienne fiche est une source, comme mes notes. Relève toutes ses idées à l’étape 2, en regroupant celles qu’elle répète.
- Elle contient souvent une section « Questions » ou « Décisions confirmées » à la fin : mes réponses s’y trouvent, et elles priment sur le reste de la fiche.
- Quand le nouveau plan est contrôlé, compare-le à l’ancienne fiche, section par section. Remplace ensuite l’ancien fichier. S’il a des modifications non enregistrées dans git, demande-moi avant.
- Dans ta réponse, liste ce que tu n’as pas repris et pourquoi : doublon, lien vers un fichier disparu, idée remplacée par une plus récente.

## Mode mise à jour

J’ai répondu à tes questions ou j’ai de nouvelles idées.

- Modifie seulement les passages concernés.
- Retire le ◇ de ce que j’ai validé.
- Ajoute mes nouvelles idées à la section 7, à la suite, et garde les numéros existants.
- Retire les questions réglées et corrige la ligne « État ».
- Garde les cases que j’ai cochées. Si un changement touche une étape cochée, dis-le-moi : j’ai sans doute déjà écrit ce passage.

## Ta réponse

Ne recopie pas le plan. Donne-moi seulement :

1. le lien vers le fichier ;
2. les questions à trancher, avec ton conseil pour chacune ;
3. les contradictions trouvées entre mes fichiers ;
4. le compte : combien d’idées relevées, placées et en attente.

Ne modifie aucun autre fichier. Si une fiche voisine doit changer, signale-le.
