******

### Historique des versions

******

# v2.1.2

###### 2026/12/04

* `Correctif` Lorsque l'apparence du plugin diffère de celle du système (par exemple un système clair et le plugin qui suit un AutoJs6 sombre), un démarrage à froid affichait d'abord le mode et la langue du système, puis basculait vers ceux du plugin. Le plugin retient désormais la dernière langue, le dernier mode et la dernière couleur de thème d'AutoJs6, si bien que le premier écran d'un démarrage à froid les utilise déjà; sur Android 12 et versions ultérieures, il indique aussi son apparence au système, si bien qu'à partir du deuxième lancement après l'installation l'écran de démarrage l'utilise d'emblée (sur Android 11 et versions antérieures, l'écran de démarrage suit toujours le système)
* `Amélioration` Remplacement des liens vers autojs6.com par leurs adresses GitHub (ce domaine expire en mars 2027)

# v2.1.1

###### 2026/11/20

* `Amélioration` La page Historique des versions se développe et se réduit par version: une version réduite affiche sa date et le nombre d'entrées par catégorie, une version développée ne nomme chaque catégorie qu'une fois; toutes les versions peuvent être développées ou réduites d'un coup, la plus récente s'ouvre développée et le sous-titre affiche le nom du plugin
* `Amélioration` Réécriture des instructions affichées dans le Centre des plugins en cinq parties: prise en main, fonctionnalités principales, utilisation dans les scripts, prérequis et questions fréquentes
* `Dépendance` Ajout de Jetpack Compose BOM 2026.09.00 (page Historique des versions)
* `Dépendance` Mise à niveau des plugins de compilation partagés version 1.9.0 -> 1.9.7

# v2.1.0

###### 2026/10/17

* `Fonctionnalité` Avec AutoJs6 6.8.0 et versions ultérieures, la conversion chinoise de ce plugin est proposée comme outil opencc_convert à MCP Server (pour les assistants IA) et à plugins.tools dans les scripts; les noms de conversion sont les mêmes 32 que pour l'objet opencc, jusqu'à 16384 caractères par appel
* `Correctif` Dans l'interface en arabe, 3-Hanzi CC ne s'affiche plus à l'envers sous la forme Hanzi CC-3
* `Correctif` Dans l'interface en arabe, la page de l'historique des versions ne colle plus la date au numéro de version, et les entrées qui commencent par un mot anglais comme README se lisent de droite à gauche comme les autres
* `Correctif` Sur la page de l'historique des versions, les noms comme opencc et S2T des anciennes versions n'affichent plus d'accents graves en trop, qui en arabe se retrouvaient en plus à l'autre bout de la ligne

# v2.0.1

###### 2026/10/05

* `Amélioration` Les icônes du centre de plugins utilisent les tailles, positions, images claires et sombres et fonds circulaires réglés dans Icon Studio, avec les sources et paramètres permettant de les reproduire
* `Amélioration` Les icônes des informations d'application Android utilisent les illustrations et les fonds clairs et sombres d'Icon Studio, en conservant les images transparentes du centre de plugins et les choix du lanceur

# v2.0.0

###### 2026/10/04

* `Note` L'identifiant passe de io.github.supermonster003.autojs6.plugin.opencc à io.github.supermonster003.autojs6.plugin.three.hanzi.cc. Android installe une application distincte; les anciennes applications et leurs données peuvent être conservées, sans migration automatique des paramètres
* `Amélioration` 3-Hanzi CC utilise le dessin Hanzi fourni par le mainteneur dans son accueil, son lanceur, sa documentation et le centre de plugins

# v1.5.0

###### 2026/09/30

* `Fonctionnalité` Choisissez une icône de lanceur adaptative claire, sombre, automatique (par défaut) ou transparente dans les paramètres. Les couleurs automatiques et la transparence dépendent du lanceur.
* `Correctif` Les mises à jour conservent une seule entrée de lanceur et un choix d'icône antérieur explicite. L'apparence de l'hôte est lue en arrière-plan sans interrompre une sélection en cours.
* `Amélioration` Paramètres de langue, de mode sombre, de couleur et d'icône harmonisés, avec surfaces neutres, contrôles thématiques et dialogues de confirmation. Prévisualisez les couleurs prédéfinies ou HEX/RGB avant de valider. Annuler conserve les paramètres enregistrés.
* `Amélioration` Taille visuelle harmonisée des icônes du lanceur et du Centre de plugins, avec des fonds transparents et des motifs noirs, blancs ou gris neutres

# v1.4.2

###### 2026/09/19

* `Correctif` Avertissements de lecture SDK XML v4 avec AGP 9.1 et contrôles d'alignement natif des APK déclenchés par erreur lors de l'assemblage des tests unitaires JVM, avec les plugins de compilation partagés 1.8.3
* `Amélioration` Après compileSdk, targetSdk passe à 37 (Android 17) ; le comportement du plugin ne dépend pas de la nouvelle cible

# v1.4.1

###### 2026/09/15

* `Amélioration` compileSdk passe à 37 (Android 17) ; targetSdk reste à 36 jusqu'à la vérification du comportement dépendant de la cible

# v1.4.0

###### 2026/09/13

* `Fonctionnalité` Unifier l'interface autonome avec Material 3 et ajouter les pages de paramètres, de présentation et d'historique, avec le choix de la langue et du thème
* `Fonctionnalité` Ajouter les recherches manuelles et automatiques facultatives de mises à jour GitHub, un intervalle de 12 heures et la gestion des versions ignorées; le texte converti reste sur l'appareil
* `Correctif` Utiliser des dates de compilation en anglais indépendamment de la langue de la machine
* `Correctif` Indiquer uniquement les ABI natives présentes dans l’APK installé
* `Correctif` Comparer correctement les identifiants numériques des préversions lors de la recherche de mises à jour
* `Amélioration` Ponctuation cohérente dans les textes de l'interface
* `Amélioration` Vérification à la compilation de l'alignement des pages de 16 KB des bibliothèques natives 64 bits, avec contrôle du contrat manifest et rapports JSON
* `Amélioration` Harmonisation de l'activation, des métadonnées, de la documentation traduite et de la collecte des APK signés

# v1.3.0

###### 2026/09/03

* `Note` Le même APK fonctionne désormais à la fois comme application autonome entièrement hors ligne sur Android 7.0+ et comme plugin AutoJs6 existant; seul le mode plugin nécessite AutoJs6
* `Fonctionnalité` Ajout d'un lanceur et d'un éditeur entièrement hors ligne pour les 14 types de conversion OpenCC, avec conversion, annulation, effacement, collage, permutation, copie et partage, traitement des textes longs en arrière-plan et restauration après rotation ou recréation du processus
* `Fonctionnalité` Ajout d'une interface autonome en 10 langues avec thèmes clair/sombre, RTL, grandes polices, sémantique TalkBack et ordre de navigation, raccourcis clavier, zones indépendamment défilables et sélectionnables, et dispositions adaptatives pour téléphone, tablette et écran partagé
* `Amélioration` Partage d'un unique moteur officiel OpenCC à l'échelle du processus entre les entrées autonome et Binder, tout en conservant l'applicationId, l'identité de signature, la limite de permission du plugin, les numéros de transaction AIDL et les valeurs par défaut hors ligne/sans historique
* `Amélioration` Extension de la validation à minSdk 24, ARM 32 bits, arm64, x86, x86_64 et aux vraies pages de 16 Ko; audit des propriétés locale, manifest, R8, ELF et ZIP des APK finaux, avec captures d'interface brutes et reproductibles
* `Amélioration` Vérification que la mise à niveau sur place depuis v1.2.0 conserve l'UID du paquet et le service du plugin tout en ajoutant exactement un lanceur, puis exécution de conversions UI et Binder brut historique sur la release signée et minifiée

# v1.2.0

###### 2026/09/01

* `Note` Les dictionnaires d'OpenCC 1.4.2 modifient intentionnellement quelques résultats, notamment `复盘` -> `復盤`, `内卷` -> `內捲`, la préservation de `什么怎么这么` et `内存条` -> `記憶體模組`; la liste complète est dans le rapport de migration
* `Amélioration` Compiler directement OpenCC 1.4.2 officiel et les dictionnaires de la même version dans une bibliothèque JNI liée statiquement par ABI, tout en conservant une conversion entièrement hors ligne
* `Amélioration` Prendre en charge les appareils à pages de 16 KB avec NDK 28.2, l'alignement ELF et ZIP sur 16 KB et une vérification Binder sur un véritable émulateur 16 KB
* `Amélioration` Installer atomiquement le ZIP de ressources verrouillé avec contrôle de taille et SHA-256, récupération automatique après corruption, conversion JNI sûre pour Unicode et mise en cache des convertisseurs utilisés à chaud
* `Dépendance` Supprimer l'encapsulation non maintenue `com.github.brooklet:android-opencc:1.2.2` et verrouiller OpenCC officiel `ver.1.4.2` au commit `025f371dc76b598d77384fbdab90c937471844d8`
* `Dépendance` Documenter les sources et licences intégrées d'OpenCC, Marisa Trie, Darts Clone et RapidJSON dans `THIRD_PARTY_NOTICES.md`

# v1.1.0

###### 2026/09/01

* `Fonctionnalité` Passage au contrat de plugin OpenCC version 2 avec `getSupportedConversionTypes()`, afin que les hôtes récents découvrent les 14 types de conversion réellement pris en charge
* `Fonctionnalité` Ajout de `convertBatch(texts, conversionType)` pour convertir jusqu'à 1024 segments de texte en un seul aller-retour Binder, tout en conservant le traitement élément par élément pour les anciens hôtes
* `Fonctionnalité` Ajout de `convertChain(text, conversionTypes)` pour exécuter jusqu'à 32 étapes en un seul appel, ce qui réduit les méthodes composées des hôtes récents de 3 allers-retours Binder au maximum à 1
* `Amélioration` Transmission des instructions localisées via `PluginInfo.instruction` et publication de la version du contrat et des types de conversion pris en charge dans les capabilities
* `Amélioration` Conservation des méthodes AIDL et numéros de transaction d'origine, avec des tests unitaires et Binder réels couvrant les appels étendus, le repli hérité, les limites de taille et les erreurs
* `Amélioration` Uniformiser la mise en page du README et la gestion des versions de la plateforme Gradle

# v1.0.2

###### 2026/08/31

* `Note` Cette version améliore uniquement la documentation et le processus de compilation; le comportement de conversion OpenCC et les 14 types de conversion principaux restent inchangés
* `Amélioration` Refonte du README dans les 10 langues avec les étapes d'installation, un guide de sélection des paquets, une vérification rapide, la liste complète des 33 méthodes de script, une FAQ et des précisions sur les permissions et la sécurité
* `Amélioration` Génération des instructions du centre de plugins depuis la même source JSON localisée que le README et le CHANGELOG, afin de synchroniser tous les documents Android depuis une source unique
* `Amélioration` Renforcement de la validation de la documentation et exécution dans GitHub Actions, avec détection automatique des structures incohérentes entre langues, des fichiers générés désynchronisés, des artefacts orphelins, des versions non alignées et des marqueurs résiduels
* `Amélioration` Ajout de ROADMAP.md avec des listes de jalons vérifiables pour la documentation, l'ingénierie, les capacités de conversion et l'évolution de l'environnement d'exécution
* `Amélioration` Migration de la configuration Gradle vers `org.autojs.build.platform-versions` 1.4.1 et utilisation de foojay pour la résolution automatique du JDK, afin de simplifier et d'uniformiser l'environnement de compilation

# v1.0.1

###### 2026/07/14

* `Amélioration` Distribution de paquets séparés par architecture de processeur (ABI): paquets à ABI unique pour `arm64-v8a`, `armeabi-v7a`, `x86_64` et `x86`, plus un paquet `universal` regroupant toutes les architectures, afin que chaque appareil n'installe que le nécessaire et que les téléchargements restent légers
* `Amélioration` Signalement de la liste des ABI prises en charge dans les informations du plugin, afin qu'AutoJs6 et le centre de plugins puissent identifier les variantes du plugin adaptées à l'appareil actuel
* `Amélioration` Ajout de la version, de l'ABI et de la somme de contrôle CRC32 aux noms des fichiers APK publiés, ce qui facilite la vérification de l'intégrité des fichiers téléchargés

# v1.0.0

###### 2026/07/14

* `Fonctionnalité` Première version stable: fournit à AutoJs6 la conversion de chinois OpenCC sous forme de plugin autonome, l'ID du plugin et le moteur étant tous deux `opencc`
* `Fonctionnalité` Découverte et appel automatiques du plugin par AutoJs6 via `org.autojs.plugin.OPENCC`; il fonctionne dès l'installation, sans configuration ni redémarrage
* `Fonctionnalité` Prise en charge des 14 types de conversion standard OpenCC, couvrant la conversion simplifié-traditionnel, les variantes de Hong Kong et de Taïwan ainsi que le shinjitai japonais: `S2T`/`S2TW`/`S2TWP`/`S2HK`/`T2S`/`T2TW`/`T2HK`/`T2JP`/`TW2S`/`TW2T`/`TW2SP`/`HK2S`/`HK2T`/`JP2T`
* `Fonctionnalité` Métadonnées du plugin et instructions d'utilisation localisées en 10 langues: chinois simplifié, chinois traditionnel de Hong Kong, chinois traditionnel de Taïwan, anglais, français, espagnol, japonais, coréen, russe et arabe
* `Fonctionnalité` README multilingue avec des exemples d'utilisation, des instructions de compilation et des liens associés
