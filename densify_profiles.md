```
usage: densify_profiles.py [-h] [--verbose]
                          [--infile_lignes_contraintes INFILE_LIGNES_CONTRAINTES]
                          [--attr_profils_travers ATTR_PROFILS_TRAVERS]
                          [--pas_long PAS_LONG]
                          (--pas_trans PAS_TRANS | --nb_pts_trans NB_PTS_TRANS)
                          [--dist_max DIST_MAX] [--project_straight_line]
                          infile_axe infile_profils_travers outfile_profiles

densify_profiles.py

Interpolate intermediate cross-sections

positional arguments:
  outfile_profiles      fichier de sortie contenant les profils en travers
                        (i3s, georefC, shp)

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --infile_lignes_contraintes INFILE_LIGNES_CONTRAINTES
                        fichier d'entrée de lignes de contrainte (i2s ou shp)
                        (default: None)
  --attr_profils_travers ATTR_PROFILS_TRAVERS
                        attribut pour identifier les profils en travers
                        (default: None)
  --pas_long PAS_LONG   pas d'interpolation longitudinal (en m) (default:
                        None)
  --pas_trans PAS_TRANS
                        pas d'interpolation transversal (en m) (default: None)
  --nb_pts_trans NB_PTS_TRANS
                        nombre de noeuds transveralemen (default: None)
  --dist_max DIST_MAX   distance de recherche maxi des 'intersections fictifs'
                        pour les limites de lits (en m) (default: 0.01)
  --project_straight_line
                        modifie les profils avec une projection plane sur la
                        ligne berge-à-berge (default: False)

Fichiers d'entrée obligatoires:
  infile_axe            fichier d'entrée de l'axe hydraulique (i2s ou shp)
  infile_profils_travers
                        fichier d'entrée de profils en travers (i3s ou shp)
```

