# TatooineMesher User Documentation

<img src="https://github.com/CNR-Engineering/TatooineMesher/raw/master/media/logo_tatooinemesher_256px.png" width="168px" />

The 4 command line scripts of TatooineMesher are documented in this wiki:
* [[densify_cross_sections.py]] : interpolate initial and intermediate cross-sections
* [[mesher_and_interpolator.py]]: mesh and interpolate from a set of cross-sections
* [[mesh_crue10_run.py]] : visualize Crue10 model geometry and results
* [[mesh_mascaret_run.py]] : visualize Mascaret model geometry and results

Click on the link above or use the sidebar to navigate to the corresponding script.
These script files are located in the `cli` folder.

The present documentation also covers:
* [[Mesher options]]
* [[Interpolator options]]
* [[File formats]]

## Usage

The scripts are available in *command line* only.
To display the help message of a tool, use the `-h` argument.

Here is an example:
```bash
cd cli
densify_profiles.py -h
```

## Reference
_TatooineMesher: Anisotropic interpolation from 1D cross-sections and 2D channel mesher_, L. Duron, F.-X. Cierco and K. Saad, **XXVIth TELEMAC-MASCARET User Conference 2019**, Toulouse (France).

Associated files can be downloaded below:
* [paper (8 pages)](https://github.com/CNR-Engineering/TatooineMesher/raw/master/media/publi/article/TUC2019_paper_Duron-et-al_TatooineMesher.pdf)
* [oral presentation (15 slides)](https://github.com/CNR-Engineering/TatooineMesher/raw/master/media/publi/presentation/TUC2019_slides_Duron-et-al_TatooineMesher.pdf)
