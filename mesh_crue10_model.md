```
usage: write_cli_usage.py [-h] [--verbose]
                          [--types_branches {2,6,15,20} [{2,6,15,20} ...]]
                          [--pas_long PAS_LONG] [--pas_trans PAS_TRANS]
                          [--dist_max DIST_MAX] [--constant_ech_long]
                          [--outfile_mesh OUTFILE_MESH]
                          [--outfile_semis OUTFILE_SEMIS]
                          infile_etu model_name

Génération d'une surface 2D à partir de la géométrie d'un modèle Crue10
Variables :
* FOND
* FROTTEMENT
* IS_LIT_ACTIF

Branches: seules les branches avec des SectionProfil et/ou SectionIdem sont traitées :
- EMHBrancheSeuilTransversal (type 4)
- EMHBrancheStrickler (type 6)
- EMHBarrageFilEau (type 15)
- EMHBrancheSaintVenant (type 20)
L'option `--types_branches` permet de sélectionner les types de branches à traiter.

Particularités :
- SectionProfil: les sections situées aux extrémités (amont/aval) des branches sont replacées pour correspondre
    géographiquement au début/fin de la branche
- SectionIdem:
    - l'abscisse curviligne xp est normalisée (par la géométrie)
    - la traceProfil est copiée (si la SectionProfil originale est au même endroit) ou regénérée (perpendiculaire à la branche)
- Les branches non actives sont également traitées

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)

Modèle Crue10 à traiter:
  infile_etu            fichier d'étude Crue10 (etu.xml)
  model_name            nom du modèle
  --types_branches {2,6,15,20} [{2,6,15,20} ...]
                        Type des branches à considérer (liste d'entiers) : 2 =
                        BrancheSeuilTransversal, 6 = BrancheStrickler, 15 =
                        BrancheBarrageFilEau, 20 = BrancheSaintVenant
                        (default: [20])

Paramètres pour la génération du maillage 2D:
  --pas_long PAS_LONG   pas d'interpolation longitudinal (en m) (default: 5)
  --pas_trans PAS_TRANS
                        pas d'interpolation transversal (en m) (default: 3.5)
  --dist_max DIST_MAX   distance de recherche maxi des 'intersections fictifs'
                        pour les limites de lits (en m) (default: 0.01)
  --constant_ech_long   méthode de calcul du nombre de profils interpolés
                        entre profils : par profil (constant, ie True) ou par
                        lit (variable, ie False) (default: False)

Fichiers de sortie:
  --outfile_mesh OUTFILE_MESH
                        maillage au format : slf (Telemac), t3s (BlueKenue),
                        ou xml (LandXML pour ArcGIS) (default: None)
  --outfile_semis OUTFILE_SEMIS
                        semis de points au format xyz (correspond aux noeuds
                        du maillage (default: None)
```

