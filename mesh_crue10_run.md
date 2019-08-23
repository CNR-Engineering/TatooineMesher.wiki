```
usage: mesh_crue10_run.py [-h] [--verbose] [--infile_rcal INFILE_RCAL]
                          [--calc_trans CALC_TRANS]
                          [--pattern_branchs PATTERN_BRANCHS [PATTERN_BRANCHS ...]]
                          [--dist_max DIST_MAX] [--pas_long PAS_LONG]
                          (--pas_trans PAS_TRANS | --nb_pts_trans NB_PTS_TRANS)
                          [--constant_ech_long]
                          infile_etu model_name outfile_mesh

Génération d'un fichier résultat 2D (format Telemac) avec plusieurs variables et éventuellement plusieurs temps.
La taille des éléments du maillage est controlable.
Seulement les résultats (ou données) aux sections rattachées à des branches 20 sont considérées.

Si un fichier rcal est spécifié alors on peut traiter :
- tous les calculs permanents
- un calcul transitoire en spécifiant son nom dans l'argument `--calc_trans`

Les variables écrites dans le fichier de sortie sont :
* FOND
* IS LIT ACTIVE (0 = lit inactif, 1 = lit actif)
* FROTTEMENT (moyenne sur la verticale si plusieurs valeurs)
* Les variables supplémentaires si un résultat est lu sont :
    * HAUTEUR D'EAU (la variable 'Z' est nécessaire)
    * VITESSE SCALAIRE (seulement si la variable 'Vact' est présente)

TODO:
* Tenir compte des lignes de contrainte (lit numérotés)
* Support des casiers?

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
  --infile_rcal INFILE_RCAL
                        fichier de résultat (rcal.xml) (default: None)
  --calc_trans CALC_TRANS
                        nom du calcul transitoire à traiter (sinon considère
                        tous les calculs permanents) (default: None)
  --pattern_branchs PATTERN_BRANCHS [PATTERN_BRANCHS ...]
                        chaîne(s) de caractères pour ne conserver que les
                        branches dont le nom contient une de ces expressions
                        (default: None)

Paramètres pour la génération du maillage 2D:
  --dist_max DIST_MAX   distance de recherche maxi des 'intersections fictifs'
                        pour les limites de lits (en m) (default: 0.01)
  --constant_ech_long   méthode de calcul du nombre de profils interpolés
                        entre profils : par profil (constant, ie True) ou par
                        lit (variable, ie False) (default: False)

Fichier de sortie:
  outfile_mesh          Résultat 2D au format slf (Telemac)
```

