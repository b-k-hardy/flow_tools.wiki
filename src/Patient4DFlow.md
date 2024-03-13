Module src.Patient4DFlow
========================

Functions
---------

    
`full_run(patient_id, data_path, seg_path)`
:   

    
`main()`
:   

    
`um19_check()`
:   

Classes
-------

`Patient4DFlow(ID: str, data_directory: str, seg_path: str = 'user')`
:   

    ### Methods

    `add_flow(self, path_input: str = 'user') ‑> tuple[numpy.ndarray, numpy.ndarray, numpy.floating]`
    :

    `add_mag(self, path_input)`
    :

    `add_segmentation(self, path_input)`
    :

    `add_skeleton(self)`
    :

    `check_orientation(self)`
    :

    `convert_to_vti(self, output_dir: None | str = None) ‑> None`
    :

    `draw_planes(self)`
    :

    `export_to_mat(self, output_dir: None | str = None) ‑> None`
    :

    `get_ste_drop(self)`
    :   _summary_

    `plot_dp(self)`
    :