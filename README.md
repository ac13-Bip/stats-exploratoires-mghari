# Le Congrès américain vieillit-il ? Âge des élus de 1919 à 2023

**Équipe :** Ali Mghari (seul) · Statistiques exploratoires · 16–17 décembre 2026

**Jeu de données :** `congres_usa` ([fiche](catalogue/congres_usa/FICHE.md))

## Question

Le Congrès des États-Unis est souvent décrit comme de plus en plus âgé. Nous avons voulu le vérifier avec les données, à travers trois questions :

1. L'âge des élus au début de la législature a-t-il augmenté entre 1919 et 2023 ?
2. Les sénateurs sont-ils plus âgés que les représentants, et de combien d'années ?
3. La répartition des générations est-elle la même chez les démocrates et chez les républicains en 2023 ?

## Jeu de données

Les données viennent de FiveThirtyEight, à partir de l'annuaire officiel du Congrès et de la base VoteView (licence CC BY 4.0). Une ligne correspond à un élu (sénateur ou représentant) pendant une législature de deux ans, de 1919 à 2023. Les 29 120 lignes ont toutes été gardées après la préparation : il n'y avait ni valeur manquante, ni doublon, ni valeur impossible. Les tests portent sur la seule législature de 2023 (536 élus), où chaque élu n'apparaît qu'une fois.

## Reproduire l'analyse

```bash
git clone https://github.com/ac13-Bip/stats-exploratoires-mghari.git
cd stats-exploratoires-mghari
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

Remarque : sur l'ordinateur utilisé, Windows (Contrôle intelligent des applications) bloque une partie de `statsmodels`. Les deux imports de `statsmodels` sont donc en commentaire dans la première cellule. L'analyse ne s'en sert pas.

## Résultats clés

1. **Le Congrès a vieilli de près de 7 ans, surtout depuis 1981.** L'âge moyen des élus passe de 51,7 ans en 1919 à 58,6 ans en 2023 (+6,8 ans ; test par permutation p < 0,0001, test de Welch p = 2,5 × 10⁻²³). Il était resté stable autour de 52–54 ans jusqu'aux années 1970 et avait même atteint un minimum de 49,5 ans en 1981.
2. **Les sénateurs sont plus âgés que les représentants : de 5,1 ans en moyenne sur 1919–2023, et de 6,6 ans en 2023.** En 2023, l'âge moyen est de 63,9 ans au Sénat contre 57,3 ans à la Chambre (intervalle de confiance à 95 % de 4,2 à 9,1 ans ; p = 2,4 × 10⁻⁷ ; d de Cohen = 0,57, effet moyen). Une grande partie de cet écart vient de l'ancienneté : chez les élus à leur 7ᵉ législature ou plus, il tombe à 1,8 an.
3. **En 2023, démocrates et républicains ont presque la même répartition de générations.** Les Boomers représentent 47,9 % des démocrates et 49,3 % des républicains, la Gen X 34,1 % et 37,5 %. Le test du khi-deux ne montre pas de différence (χ² = 5,45 ; p = 0,14 ; V de Cramér = 0,10).

![Âge moyen des élus au début de chaque législature, 1919–2023](figures/age_moyen_par_legislature.png)

*Lecture : l'âge moyen reste autour de 52–54 ans de 1919 aux années 1970, descend à 49,5 ans en 1981, puis augmente jusqu'à 58,6 ans en 2023. La courbe du Sénat est au-dessus de celle de la Chambre sur toute la période : en 2023, 63,9 ans contre 57,3 ans.*

## Limites

- **Les lignes ne sont pas indépendantes sur 1919–2023.** Un élu apparaît une fois par législature : les élus restés longtemps, souvent plus âgés, pèsent davantage dans les moyennes. Les tests portent donc sur des législatures précises (2023, ou 1919 face à 2023), et leurs conclusions ne valent que pour ces années-là.
- **Description, pas causalité.** Les données ne disent pas pourquoi le Congrès vieillit. Le vieillissement de la population, l'avantage des sortants à la réélection ou le coût des campagnes sont des explications possibles, mais aucune variable du fichier ne permet de les tester. L'écart entre Sénat et Chambre dépend aussi de l'ancienneté et des âges minimum (25 ans à la Chambre, 30 ans au Sénat).
- **Ce que le khi-deux ne dit pas.** Ne pas trouver de différence de générations entre les partis ne prouve pas qu'il n'y en a aucune : la génération Silent ne compte que 27 élus en 2023, trop peu pour détecter un écart modeste.

## Répartition du travail

Projet réalisé seul : Ali Mghari a choisi le jeu de données et les questions, et a fait la relecture et les commits.

## Usage de l'IA

- **Outil :** Claude (Anthropic).
- **Ce qui lui a été demandé :** M'aider avec le code du notebook, et une première version de toutes les interprétations en Markdown, à partir du modèle du cours, du jeu `congres_usa` ; résoudre l'erreur d'import de `statsmodels` .
- **Ce que j'ai gardé ou modifié :** * chiffres vérifiés dans les sorties des cellules, interpretations*

## Sources

- Données : FiveThirtyEight. *Congress Today Is Older Than It's Ever Been*, données `congress-demographics/data_aging_congress.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code : squelette du notebook repris du modèle du cours ; code écrit avec l'aide de Claude (voir *Usage de l'IA*). Aucun code repris d'un site ou d'un tutoriel.

