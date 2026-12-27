# ASTER – Audit d’imagerie du CCR (CASE 3)

Module *Open Science & Free Software*, Master 1 Sciences pharmacologiques.

## 1. Objectif et contributions

Deux laboratoires (Northbridge et Westhaven) analysent les mêmes images simulées et concluent différemment sur l’effet d’un traitement du cancer colorectal (marqueur EpCAM). Nous avons refait les mesures de façon indépendante pour déterminer quelles affirmations sont soutenues par les données.

| Membre (pseudonyme) | Contribution |
|---|---|
| G3-A | Mise en place de Git ; mesures IHC |
| G3-B | Mesures IF ; comptage vivant/mort |
| G3-C | Test du seuil ; rapport |
| G3-D | Notebook Python et graphiques ; publication GitHub et formulaire |

## 2. Méthodes

Logiciels : Fiji (ImageJ 2.18.0/1.54p, Java 21.0.13), Python dans Google Colab (pandas, matplotlib), Git. Les 14 images originales n’ont pas été modifiées.

### IHC (9 images, image entière)
1. *Image > Color > Colour Deconvolution*, vecteurs **H DAB** ; analyse du canal DAB (Colour_2).
2. Seuil **0–120**, *Dark background* décoché, identique pour les 9 images.
3. *Set Measurements* : *Area fraction* et *Limit to threshold* ; mesure avec la touche M (%Area).

La borne 120 a été proposée par le seuillage automatique *Default* sur IHC_POS_01, vérifiée visuellement, puis contrôlée sur IHC_NEG_01 (0,000 %). Les contrôles négatifs (sans anticorps primaire) permettent d’estimer le signal non spécifique. La comparaison n’a de sens qu’avec des paramètres identiques entre conditions.

Ordre des lignes dans [ihc_results.csv](results/ihc_results.csv) : POS_01, NEG_01, NEG_02, NEG_03, POS_02, POS_03, TRT_01, TRT_02, TRT_03.

**Test d’un choix méthodologique.** Sur IHC_TRT_01, le seuil 0–75 (utilisé par Westhaven pour les champs traités) donne **8,53 %**, contre **18,74 %** avec 0–120, soit une valeur inférieure de 54,5 % sur la même image. Preuves : [capture 0–75](results/ihc_test_0-75.png), [capture 0–120](results/ihc_test_0-120.png), [tableau](results/ihc_threshold_test.csv).

### Immunofluorescence (3 images)
*Image > Color > Split Channels*, canal rouge, *Mean gray value* sur l’image entière, sans seuil ni binarisation. Ordre des lignes dans [if_results.csv](results/if_results.csv) : NEG, POS, TRT. Preuve des réglages : [capture IF](results/proof_if_settings.png).

### Comptage vivant/mort (2 images)
Canaux vert (vivantes) et rouge (mortes) ; seuil **78–255** (*Dark background*) pour les quatre comptages, valeur automatique obtenue sur le canal vert de VIAB_BEFORE ; *Apply*, *Fill Holes*, *Watershed* ; *Analyze Particles* : taille 200–Infinity px², circularité 0–1, objets de bordure exclus.

| Comptage | Tableau | Contours numérotés |
|---|---|---|
| Avant, vivantes | [csv](results/viab_before_live.csv) | [png](results/viab_before_live.png) |
| Avant, mortes | [csv](results/viab_before_dead.csv) | [png](results/viab_before_dead.png) |
| Après, vivantes | [csv](results/viab_after_live.csv) | [png](results/viab_after_live.png) |
| Après, mortes | [csv](results/viab_after_dead.csv) | [png](results/viab_after_dead.png) |

Preuve des réglages : [capture du comptage](results/proof_counting_settings.png).

Fiabilité : les contours permettent un contrôle visuel. Watershed sépare des cellules accolées mais peut en fragmenter certaines.

Viabilité apparente = vivantes / (vivantes + mortes) × 100.

## 3. Évaluation FAIR

| Principe | Insuffisances du dossier | Conséquences | Améliorations |
|---|---|---|---|
| Findable | Pas d’identifiant pérenne ni de métadonnées descriptives | Données difficiles à citer et retrouver | Dépôt archivé avec DOI (ex. Zenodo), fiche de métadonnées |
| Accessible | Résultats transmis comme fichiers isolés, sans conditions d’accès décrites | Vérification externe limitée | Dépôt public documenté |
| Interoperable | Pas de dictionnaire de données ni de calibration ; *mean_red* désigne deux grandeurs différentes | Comparaisons trompeuses | Définir chaque métrique, son unité et sa méthode |
| Reusable | Pas de licence, versions logicielles et provenance non précisées ; export non contrôlé | Réutilisation incertaine | Licence, versions, scripts, contrôle qualité |

La note interne fictive n’est pas publiable : elle est exclue par [.gitignore](.gitignore) avant le premier commit.

## 4. Qualité des données et nettoyage

Source intacte : [measurements_raw.csv](measurements_raw.csv), 34 lignes.

| Problème | Ligne concernée | Décision |
|---|---|---|
| Doublon exact | Northbridge, IHC_NEG_01 | Une occurrence conservée |
| Doublon exact | Westhaven, IHC_NEG_02 | Une occurrence conservée |
| Valeur manquante | Northbridge, IHC_NEG_02 | Écartée, sans imputation |
| Valeur impossible (140 %) | Westhaven, IHC_TRT_03 | Exclue, sans correction |

Après nettoyage : **30 lignes** ([measurements_clean.csv](results/measurements_clean.csv)). Conséquences : la moyenne négative de Northbridge et la moyenne traitée de Westhaven reposent sur 2 champs. La diminution IHC de Westhaven passe de 82,40 % (rapport) à 84,30 %.

## 5. Résultats

Données réunies : [comparison_all.csv](results/comparison_all.csv). Code et sorties : [notebook](analysis_starter.ipynb).

### IHC : surface DAB positive moyenne (%)
| Équipe | Négatif | Positif | Traité | Diminution |
|---|---:|---:|---:|---:|
| Indépendante | 0,00 (n=3) | 49,96 (n=3) | 21,32 (n=3) | **57,33 %** |
| Northbridge | 0,07 (n=2) | 66,61 (n=3) | 47,98 (n=3) | 27,97 % |
| Westhaven | 0,00 (n=3) | 55,51 (n=3) | 8,72 (n=2) | 84,30 % |

![Comparaison IHC](results/figures/ihc_comparison.png)

[Synthèse IHC](results/ihc_summary.csv)

### Immunofluorescence : valeur du canal rouge (0–255)
| Équipe | Négatif | Positif | Traité | Diminution |
|---|---:|---:|---:|---:|
| Indépendante | 1,58 | 64,05 | 28,81 | **55,01 %** |
| Northbridge | 1,58 | 64,05 | 28,81 | 55,01 % |
| Westhaven (binarisée) | 0,00 | 135,57 | 42,19 | 68,88 % |

### Viabilité apparente
| Équipe | Avant : vivantes / mortes | Viabilité | Après : vivantes / mortes | Viabilité |
|---|---|---:|---|---:|
| Indépendante | 69 / 5 | 93,24 % | 32 / 30 | 51,61 % |
| Northbridge | 37 / 6 | 86,05 % | 29 / 29 | 50,00 % |
| Westhaven | 52 / 5 | 91,23 % | 28 / 27 | 50,91 % |

![Comparaison de la viabilité](results/figures/viability_comparison.png)

[Synthèse de la viabilité](results/viability_summary.csv)

## 6. Verdict scientifique

- **IHC.** Une diminution du marquage est observée par les trois équipes, mais son amplitude dépend du seuil. La « baisse modeste » de Northbridge n’est pas retrouvée ; son seuil large (0–200) l’explique vraisemblablement, sans que nous l’ayons testé. La « forte baisse » de Westhaven est exagérée par des seuils différents selon la condition, comme le montre notre test.
- **Immunofluorescence.** La diminution d’environ 55 % de l’intensité moyenne concorde avec Northbridge. La mesure de Westhaven, faite après binarisation (≥ 50), reflète la proportion de pixels au-dessus du seuil et non l’intensité du marqueur.
- **Viabilité.** La baisse de la viabilité apparente (environ 93 % à 52 %) est concordante. Les effectifs diffèrent selon le seuil et la séparation des objets ; l’affirmation qu’un seuil peu restrictif conserve tous les objets n’est pas démontrée.

**Conclusion :** les données soutiennent une diminution du signal EpCAM et de la viabilité apparente dans ces images, mais aucune des deux interprétations de l’IHC telle qu’elle est formulée.

## 7. Limites

- Images simulées ; les images traitées IHC et IF sont des dérivés numériques des champs positifs, non des réplicats biologiques : aucune efficacité biologique du traitement ne peut être conclue.
- Très peu de champs (un seul par condition pour l’IF et la viabilité) ; aucun test statistique.
- Seuils choisis par un opérateur ; la sensibilité du comptage au seuil et à Watershed n’a pas été évaluée.
- Les tableaux Fiji IHC et IF ne contiennent pas les noms d’images : la correspondance repose sur l’ordre indiqué ci-dessus.

## 8. Reproduire l’analyse

1. Cloner le dépôt et appliquer les réglages de la section 2 aux fichiers de `images/`.
2. Vérifier les 16 valeurs de [fiji_results.csv](fiji_results.csv).
3. Ouvrir `analysis_starter.ipynb` dans Google Colab, exécuter toutes les cellules et charger `measurements_raw.csv` et `fiji_results.csv`.

Rapports examinés : [Northbridge](NORTHBRIDGE_REPORT.md), [Westhaven](WESTHAVEN_MEMO.md).

## Assistance utilisée

Un assistant IA (Claude, Anthropic) a été utilisé pour guider les étapes Git et Fiji, rédiger le code Python du notebook, reporter nos mesures dans `fiji_results.csv` et rédiger une première version de ce rapport. Les mesures Fiji ont été réalisées par le groupe.
