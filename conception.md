# 📑 Conception technique – Renommeur de fichiers 📑

## 1. 📝 Présentation du projet

Le Renommeur de fichiers est un utilitaire développé en **Node.js**, destiné à automatiser le nettoyage et l'uniformisation des noms de fichiers dans un dossier.

Le projet propose deux modes d'utilisation complémentaires :

- **Une interface web locale**, accessible depuis un navigateur, pour sélectionner un dossier, paramétrer les règles de traitement et visualiser les résultats.
- **Une interface en ligne de commande (CLI)**, permettant de lancer directement les opérations à partir d'un terminal.

L'application a été conçue sans dépendance externe. Elle s'appuie exclusivement sur les modules natifs de Node.js et sur les technologies web standards.

La logique métier est centralisée dans un module commun afin de garantir un comportement identique, quel que soit le mode d'utilisation.

## 2. 🚀 Objectifs et fonctionnalités

L'objectif principal est de simplifier le nettoyage de fichiers tout en conservant une maîtrise des opérations réalisées.

Les principales fonctionnalités sont :

- Suppression de préfixes personnalisables.
- Remplacements de textes personnalisés, sans distinction de casse.
- Uniformisation des noms de saisons et d'épisodes.
- Suppression optionnelle du dernier tiret et du texte qui le suit après une indication de saison et d'épisode.
- Suppression des suffixes situés après le premier caractère `_`.
- Nettoyage des points de suspension et des apostrophes.
- Suppression des accents et normalisation des caractères.
- Détection des doublons et comparaison des fichiers selon leur taille et leur date de modification.
- Simulation des modifications avant leur application.
- Liste détaillée des fichiers présents dans un dossier.
- Export des listes et des résultats au format Excel (`.xlsx`).

Le traitement est limité aux fichiers directement présents dans le dossier sélectionné : les sous-dossiers ne sont pas parcourus.

## 3. 🛠️ Architecture technique

Le projet repose sur une architecture volontairement simple, organisée autour de trois fichiers JavaScript.

| Fichier | Responsabilité |
|---|---|
| `renommer-core.js` | Centralisation des règles métier, traitement des fichiers et génération des exports Excel |
| `renommer-gui.js` | Serveur HTTP local et interface web |
| `renommer.js` | Interface en ligne de commande |

Cette organisation permet de séparer les responsabilités :

- Le cœur métier ne dépend pas de l'interface utilisée.
- Les deux interfaces sollicitent les mêmes fonctions de traitement.
- Les règles de renommage et de gestion des doublons sont définies à un seul endroit.

Le module commun expose ses fonctions avec `module.exports`, puis les interfaces les utilisent grâce au système de modules CommonJS de Node.js.

Cette séparation facilite la maintenance et évite de dupliquer les traitements.

## 4. 💡 Fonctionnement du traitement

### 4.1. Normalisation des noms de fichiers

La fonction `nouveauNom()` du fichier `renommer-core.js` centralise l'ensemble des règles de transformation.

Elle reçoit des paramètres :

- `nom` : nom initial du fichier.
- `--prefix=F-,D-,T-,spec-` : liste des préfixes à supprimer.
- `--remplacer="vostfr=>VF"` : exemple option complémentaire de transformation.

L'extension est isolée dès le début du traitement afin de ne modifier que la partie principale du nom.

Le traitement est effectué par étapes successives :

1. Suppression éventuelle d'un préfixe.
2. Application des remplacements de texte personnalisés.
3. Uniformisation des indications de saisons et d'épisodes.
4. Suppression optionnelle du texte situé après le dernier tiret suivant l'indication de saison et d'épisode.
5. Suppression de la partie située après le premier `_`.
6. Nettoyage des points de suspension.
7. Remplacement des caractères accentués.
8. Remplacement des apostrophes et normalisation des espaces.

L'ordre des opérations est important : certaines transformations doivent être effectuées avant d'autres pour préserver les informations utiles du nom d'origine.

### 4.2. Remplacements de textes personnalisés

Une nouvelle possibilité permet de définir une liste de remplacements sous la forme de couples `{ de, par }`.

Chaque remplacement est appliqué successivement au nom du fichier, sans tenir compte de la casse.

**Exemple de code – Application des remplacements**

Fichier : `renommer-core.js`, fonction `nouveauNom()`.

```javascript
if (remplacements && remplacements.length) {
  for (const { de, par } of remplacements) {
    if (!de) continue;

    const motif = new RegExp(
      String(de).replace(/[.*+?^${}()|[\]\\]/g, '\\$&'),
      'gi'
    );

    base = base.replace(
      motif,
      () => String(par == null ? '' : par)
    );
  }
}
```

Cette technique repose sur plusieurs mécanismes :

- Une boucle `for...of` parcourt les remplacements dans l'ordre défini.
- Une expression régulière est construite à partir du texte recherché.
- Les caractères spéciaux des expressions régulières sont échappés pour que la recherche porte sur un texte littéral.
- Le modificateur `i` rend la recherche insensible à la casse.
- Le modificateur `g` permet de remplacer toutes les occurrences.
- Une fonction de remplacement permet de gérer correctement les valeurs de substitution.

Les remplacements sont donc appliqués successivement. Le résultat d'un remplacement peut être pris en compte par les suivants.

Cette fonctionnalité apporte davantage de souplesse sans multiplier les règles spécifiques dans le cœur métier.

### 4.3. Normalisation des saisons et épisodes

Le programme reconnaît plusieurs formats d'écriture pour les saisons et les épisodes :

- `S01E05`
- `S01 E05`
- `Saison 1 Épisode 5`
- `Saison 1 Episode 5`

Ces différentes représentations sont converties vers un format commun : `saison 1 ep 5`.

**Exemple de code – Reconnaissance des formats**

```javascript
base = base.normalize('NFC')
  .replace(/(^|\s)(?:-\s*)?saison\s*(\d+)\s*[eé]pisode\s*(\d+)/gi,
    (m, avant, s, e) =>
      `${avant}saison ${parseInt(s, 10)} ep ${parseInt(e, 10)}`)
  .replace(/(^|\s)(?:-\s*)?[eé]pisode\s*(\d+)/gi,
    (m, avant, e) =>
      `${avant}ep ${parseInt(e, 10)}`)
  .replace(/(^|\s)(?:-\s*)?S(\d{1,2})E(\d{1,3})(?!\d)/gi,
    (m, avant, s, e) =>
      `${avant}saison ${parseInt(s, 10)} ep ${parseInt(e, 10)}`)
  .replace(/(^|\s)(?:-\s*)?S(\d{1,2}) E(\d{1,3})(?!\d)/gi,
    (m, avant, s, e) =>
      `${avant}saison ${parseInt(s, 10)} ep ${parseInt(e, 10)}`);
```

Cet extrait illustre plusieurs techniques JavaScript :

- `normalize('NFC')` harmonise la représentation Unicode des caractères.
- Les expressions régulières permettent de reconnaître plusieurs formats.
- Les groupes capturés permettent de récupérer les numéros de saison et d'épisode.
- `parseInt()` élimine les zéros non significatifs.
- Les fonctions de remplacement reconstruisent le nom dans le format souhaité.

**Exemples :**

| Nom initial | Nom normalisé |
|---|---|
| `Serie - Saison 1 Épisode 05.mkv` | `Serie saison 1 ep 5.mkv` |
| `Serie - S01E15.mkv` | `Serie saison 1 ep 15.mkv` |
| `Serie - S01 E05.mkv` | `Serie saison 1 ep 5.mkv` |

### 4.4. Coupe optionnelle après le dernier tiret

Une nouvelle option, `coupeDernierTiret`, permet de supprimer une partie supplémentaire du nom après la reconnaissance d'une saison et d'un épisode.

Lorsque cette option est activée, le programme repère la dernière indication de saison et d'épisode, puis recherche le dernier tiret situé après cette indication.

Tout le texte à partir de ce tiret est supprimé.

**Exemple de code – Détermination de la position de coupe**

```javascript
if (coupeDernierTiret) {
  const re = /saison \d+ ep \d+/g;
  let fin = -1, m;

  while ((m = re.exec(base))) {
    fin = m.index + m[0].length;
  }

  if (fin !== -1) {
    const t = base.lastIndexOf('-');

    if (t >= fin) {
      base = base.slice(0, t);
    }
  }
}
```

Le traitement utilise une expression régulière pour retrouver la dernière indication de saison et d'épisode.

La méthode `lastIndexOf()` permet ensuite de localiser le dernier tiret. La comparaison des positions garantit que la coupe ne se fait qu'après l'indication reconnue.

Cette option permet de traiter des noms comportant des informations supplémentaires après le numéro d'épisode, sans modifier systématiquement ces noms lorsque l'option n'est pas activée.

### 4.5. Gestion des accents et des caractères

La normalisation des accents utilise la décomposition Unicode `NFD`, suivie de la suppression des signes diacritiques.

Les caractères qui nécessitent un traitement particulier, comme `œ` et `æ`, sont remplacés explicitement.

Les apostrophes sont ensuite transformées en espaces et les espaces successifs sont regroupés.

Une dernière vérification empêche la création d'un nom vide : si toutes les transformations ont supprimé le contenu du nom, le nom d'origine est conservé.

### 4.6. Gestion des doublons avec les collections Map

Lors du traitement d'un dossier, il est nécessaire de suivre l'état des fichiers au fur et à mesure des opérations.

Pour cela, le projet utilise plusieurs objets `Map` :

- `etat` : associe chaque nom de fichier à sa taille.
- `dates` : associe chaque nom à sa date de modification.
- `rows` : conserve les informations du rapport pour chaque fichier d'origine.

**Exemple de code – Initialisation de l'état du traitement**

```javascript
const etat = new Map();
const dates = new Map();
const rows = new Map();

for (const e of fs.readdirSync(folder, { withFileTypes: true })) {
  if (!e.isFile()) continue;

  const st = fs.statSync(path.join(folder, e.name));

  etat.set(e.name, st.size);
  dates.set(e.name, st.mtimeMs);

  rows.set(e.name, {
    type: 'unchanged',
    source: e.name,
    taille: st.size,
    cible: e.name,
    detail: ''
  });
}
```

L'utilisation de `Map` permet de conserver une structure de données associant directement chaque fichier à ses caractéristiques.

Ces collections sont mises à jour à chaque renommage ou suppression. Elles représentent ainsi l'état théorique du dossier pendant toute la durée du traitement.

Cette approche est particulièrement utile pour détecter les collisions entre plusieurs fichiers, y compris lorsque des opérations précédentes ont déjà modifié les noms.

### 4.7. Détection et résolution des doublons

Avant de renommer un fichier, le programme vérifie si le nom cible existe déjà.

La comparaison ignore la casse afin de considérer, par exemple, `CAFE.txt` et `cafe.txt` comme des noms équivalents.

Lorsque deux fichiers entrent en collision, leur taille est comparée.

Deux modes sont disponibles :

- **Garder le plus petit** : le fichier le plus gros est supprimé.
- **Garder le plus gros** : le fichier le plus petit est supprimé.

À taille égale, le fichier le plus ancien est supprimé et le plus récent est conservé.

Si la taille et la date de modification sont toutes les deux identiques, le programme signale un conflit et ne supprime aucun des deux fichiers.

**Exemple de code – Détermination du fichier à conserver**

```javascript
const supprimerExistant = tailleDiff
  ? (gardeLePlusGros
      ? tailleExistant < tailleSrc
      : tailleExistant > tailleSrc)
  : dateExistant < dateSrc;
```

Cette condition applique une règle de décision en deux temps :

1. Comparaison des tailles, selon le mode sélectionné.
2. Si les tailles sont identiques, comparaison des dates de modification.

La règle est centralisée dans le cœur métier afin de garantir le même comportement depuis les différentes interfaces.

### 4.8. Séparation entre simulation et exécution réelle

Une précaution importante du projet consiste à distinguer la simulation du traitement de son application effective.

La fonction `traiter()` reçoit une option `apply` :

- `apply: false` : le programme calcule les opérations à effectuer, sans modifier les fichiers.
- `apply: true` : les renommages et suppressions sont réellement exécutés.

**Exemple de code – Exécution conditionnelle**

```javascript
if (!existant) {
  if (apply) {
    fs.renameSync(
      path.join(folder, nom),
      path.join(folder, cible)
    );
  }

  etat.delete(nom);
  etat.set(cible, tailleSrc);
}
```

La simulation utilise les mêmes règles de décision que l'exécution réelle. Seules les opérations physiques sur le système de fichiers sont conditionnées par `apply`.

Cette séparation permet de présenter un aperçu avant toute modification et de limiter les erreurs de manipulation.

Les suppressions étant définitives, il est recommandé de réaliser une copie du dossier avant le premier traitement.

## 5. 🖥️ Interface web et communication HTTP

### 5.1. Serveur local Node.js

Le fichier `renommer-gui.js` intègre un serveur HTTP développé avec le module natif `http` de Node.js.

Le serveur écoute sur l'adresse locale `127.0.0.1`, sur le port `3210`.

L'interface est directement intégrée au script sous forme de HTML, CSS et JavaScript natif. Aucun framework front-end ni serveur applicatif supplémentaire n'est nécessaire.

L'utilisateur lance simplement :

```bash
node renommer-gui.js
```

Le navigateur est ensuite ouvert sur l'adresse locale de l'application.

Le serveur n'étant lié qu'à `127.0.0.1`, l'interface n'est pas exposée aux autres machines du réseau local.

### 5.2. Communication entre l'interface et le serveur

L'interface communique avec le serveur au moyen de requêtes HTTP et de l'API `fetch()` du navigateur.

Les échanges de données utilisent le format JSON pour les opérations de consultation et de traitement.

Les principales routes de l'application sont :

| Route | Fonction |
|---|---|
| `/` | Affichage de l'interface |
| `/api/ls` | Consultation et navigation dans les dossiers |
| `/api/run` | Simulation ou application du traitement |
| `/api/files` | Liste des fichiers d'un dossier |
| `/api/files.xlsx` | Export Excel de la liste des fichiers |
| `/api/export.xlsx` | Export Excel du résultat du traitement |

Cette organisation permet de conserver une séparation entre la présentation de l'interface et les opérations effectuées sur le système de fichiers.

Les réponses du serveur sont exploitées par le JavaScript côté navigateur pour mettre à jour les tableaux, les compteurs et les résultats affichés.

## 6. 🧩 Génération des fichiers Excel sans bibliothèque externe

### 6.1. Construction du format XLSX

Une particularité technique du projet est la génération des fichiers Excel sans utiliser de bibliothèque spécialisée.

Le format `.xlsx` repose sur le standard Office Open XML (OOXML). Il s'agit d'une archive ZIP contenant plusieurs fichiers XML décrivant notamment :

- Le classeur et ses feuilles.
- Les données des cellules.
- Les styles.
- Les relations entre les différents éléments.

Le projet construit directement ces fichiers XML, puis les regroupe dans une archive ZIP.

La fonction `construireXlsx()` génère les cellules, les lignes, les largeurs de colonnes, les filtres et la mise en forme de l'en-tête.

### 6.2. Compression ZIP et calcul CRC32

La construction de l'archive repose sur deux techniques complémentaires :

- La compression des fichiers XML avec le module natif `zlib`.
- Le calcul d'une somme de contrôle CRC32 pour chaque entrée de l'archive.

**Exemple de code – Compression et contrôle d'intégrité**

Fichier : `renommer-core.js`, fonction `zip()`.

```javascript
for (const { name, data } of entries) {
  const nameBuf = Buffer.from(name, 'utf8');

  const comp = zlib.deflateRawSync(data);
  const crc = crc32(data);

  // Construction des en-têtes ZIP
  // puis ajout des données compressées.
}
```

`deflateRawSync()` réalise la compression des données selon l'algorithme DEFLATE.

La fonction `crc32()` calcule une valeur de contrôle à partir du contenu original. Cette valeur est intégrée aux structures de l'archive ZIP afin de permettre la vérification des données.

La fonction `zip()` construit ensuite les en-têtes locaux, le répertoire central et l'enregistrement de fin d'archive.

Cette implémentation permet de produire des fichiers Excel standards tout en conservant une application sans dépendance externe.

### 6.3. Exports disponibles

Deux types d'exports sont proposés :

**Liste des fichiers**

Contient notamment le nom, l'extension, la taille, la date de modification et le dossier d'origine.

**Résultat du traitement**

Présente l'ensemble des fichiers, y compris ceux qui n'ont pas été modifiés, avec leur nom initial, leur nouveau nom éventuel, l'action réalisée et les détails associés.

Les exports sont également accessibles depuis la ligne de commande.

## 7. 🔒 Gestion des erreurs et précautions

Le traitement des fichiers comporte plusieurs mécanismes destinés à limiter les erreurs :

- Vérification de l'existence d'un nom cible avant un renommage.
- Détection des conflits lorsque les fichiers présentent les mêmes caractéristiques.
- Conservation du nom d'origine si la normalisation produit un nom vide.
- Gestion des erreurs individuelles lors des opérations de renommage et de suppression.
- Conservation d'un rapport détaillé pour chaque fichier traité.

Les erreurs rencontrées lors d'une opération sont enregistrées dans le résultat avec leur type et leur message.

Le traitement distingue notamment les fichiers renommés, supprimés, inchangés, en conflit ou en erreur.

La simulation préalable constitue une précaution supplémentaire, particulièrement importante puisque les suppressions ne passent pas par la corbeille du système.

## 8. 🛠️ Choix techniques

Plusieurs choix ont guidé la conception de cet utilitaire.

| Choix | Intérêt |
|---|---|
| Node.js | Accès direct au système de fichiers et exécution multiplateforme |
| Modules natifs (`fs`, `path`, `http`, `zlib`) | Limitation des dépendances et simplification de l'installation |
| Séparation du cœur métier | Mutualisation des règles entre interface web et CLI |
| HTML, CSS et JavaScript natifs | Interface légère, sans framework supplémentaire |
| Collections `Map` | Suivi de l'état des fichiers pendant le traitement |
| Expressions régulières | Reconnaissance et transformation de formats de noms variés |
| Options de remplacement | Adaptation des règles de nettoyage aux besoins de l'utilisateur |
| Simulation avant application | Contrôle des opérations avant modification réelle |
| Génération OOXML manuelle | Production de fichiers Excel sans bibliothèque spécialisée |
| API HTTP locale | Communication entre l'interface et le serveur |

L'ensemble privilégie la simplicité de déploiement, l'autonomie de l'application et la maîtrise des opérations réalisées sur les fichiers.

## 9. 🚀 Évolutions possibles

L'architecture actuelle permet d'envisager plusieurs améliorations :

- Ajout suivant mes besoins.
- Ajout de règles de normalisation personnalisables.
- Possibilité de traiter récursivement les sous-dossiers.
- Ajout d'un mécanisme de sauvegarde ou de restauration des opérations.
- Extension des informations disponibles dans les exports Excel.
- Ajout de tests automatisés pour les règles de normalisation et de gestion des doublons.

Ces évolutions pourraient être intégrées sans remettre en cause la séparation actuelle entre les interfaces et le cœur métier.

## 10. 🎯 Résultat

Ce projet illustre la réalisation d'un utilitaire autonome en Node.js, combinant traitement du système de fichiers, interface web locale et ligne de commande.

Au-delà des fonctionnalités de renommage, sa conception met en œuvre plusieurs techniques intéressantes :

- Organisation modulaire et séparation des responsabilités.
- Traitement de chaînes de caractères avec expressions régulières et normalisation Unicode.
- Gestion dynamique de collections avec `Map`.
- Simulation d'opérations avant leur exécution réelle.
- Communication HTTP entre un navigateur et un serveur local.
- Génération manuelle d'un fichier Excel à partir du standard OOXML et d'une archive ZIP.

L'ensemble aboutit à une application légère, sans dépendance externe, utilisable aussi bien par une interface graphique que depuis un terminal.