```
usage: write_cli_usage.py [-h] [--verbose] [--calc_trans CALC_TRANS]
                          [--dist_max DIST_MAX] [--pas_long PAS_LONG]
                          (--pas_trans PAS_TRANS | --nb_pts_trans NB_PTS_TRANS)
                          [--constant_ech_long] [--outfile_mesh OUTFILE_MESH]
                          infile_etu model_name infile_rcal

Génération d'un résultat 2D (format Telemac) avec plusieurs variables et plusieurs temps
La taille des éléments du maillage est controlable.
Only results at sections (type 20) are considered.
Consider either all steady state calculations or a single transient calculation (specify `--calc_trans` argument).

TODO:
* Add constrainted lines between "lit numérotés"
* Add Vact with filter on active beds
* Compute Strickler coefficient (called `Kmin` or `Kact_eq` in rcal) and TAU (called `Tauact`)
* Handle casier?

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --pas_long PAS_LONG   pas d'interpolation longitudinal (en m) (default:
                        None)
  --pas_trans PAS_TRANS
                        pas d'interpolation transversal (en m) (default: None)
  --nb_pts_trans NB_PTS_TRANS
                        nombre de noeuds transveralemen (default: None)

Modèle et run Crue10 à traiter:
  infile_etu            fichier d'étude Crue10 (etu.xml)
  model_name            nom du modèle
  infile_rcal           fichier de résultat (rcal.xml)
  --calc_trans CALC_TRANS
                        nom du calcul transitoire à traiter (sinon considère
                        tous les calculs permanents) (default: None)

Paramètres pour la génération du maillage 2D:
  --dist_max DIST_MAX   distance de recherche maxi des 'intersections fictifs'
                        pour les limites de lits (en m) (default: 0.01)
  --constant_ech_long   méthode de calcul du nombre de profils interpolés
                        entre profils : par profil (constant, ie True) ou par
                        lit (variable, ie False) (default: False)

Fichier de sortie:
  --outfile_mesh OUTFILE_MESH
                        Résultat 2D au format slf (Telemac) (default: None)
```

