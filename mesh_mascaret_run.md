```
usage: mesh_mascaret_run.py [-h] [--verbose] [--infile_res INFILE_RES]
                          [--dist_max DIST_MAX] [--pas_long PAS_LONG]
                          (--pas_trans PAS_TRANS | --nb_pts_trans NB_PTS_TRANS)
                          [--constant_ech_long] [--lang {en,fr}]
                          infile_geo outfile_mesh

mesh_mascaret_run.py

Mesh Mascaret geometry and results if specified

optional arguments:
  -h, --help            show this help message and exit
  --verbose, -v         increase output verbosity (default: False)
  --pas_long PAS_LONG   longitudinal space step (in m) (default: None)
  --pas_trans PAS_TRANS
                        lateral space step (in m) (default: None)
  --nb_pts_trans NB_PTS_TRANS
                        number of nodes laterally (default: None)

Mascaret input files:
  infile_geo            Mascaret geometry file (*.georef, *.georefC)
  --infile_res INFILE_RES
                        Mascaret results file (*.opt, *.rub) (default: None)

Parameters to generate the 2D mesh:
  --dist_max DIST_MAX   maximum search distance to rescue intersections for
                        limits (in m) (default: 0.01)
  --constant_ech_long   method to compute the number of intermediate profiles:
                        per profile (constant, ie True) or per bed (variable,
                        ie False) (default: False)

Output file:
  outfile_mesh          Telemac results file
  --lang {en,fr}        Language for standard variables in output file
                        (default: fr)
```

