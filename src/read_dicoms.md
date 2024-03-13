Module src.read_dicoms
======================

Functions
---------

    
`import_all_dicoms(dir_path: str) ‑> tuple[numpy.ndarray, numpy.ndarray]`
:   Function that automatically walks through DICOM directory tree and imports 4D flow files.
    
    Args:
       dir_path (str): path to data directory
    
    Returns:
        tuple[np.ndarray, np.ndarray]: magnitude data, flow data

    
`import_flow(paths: tuple[str, str, str], vencs: tuple[int, int, int], phase_range: int = 4096, check: None | int = None) ‑> tuple[numpy.ndarray, numpy.ndarray, numpy.floating]`
:   Function that imports 4D flow phase data
    
    Args:
        paths (tuple[str, str, str]): _description_
        vencs (tuple[int, int, int]): _description_
        phase_range (int, optional): _description_. Defaults to 4096.
        check (None | int, optional): _description_. Defaults to None.
    
    Returns:
        np.ndarray: 5-dimensional array of flow data (vel component, x, y, z, t)

    
`import_mag(dicom_path: str, check: None | int = None) ‑> numpy.ndarray`
:   _summary_
    
    Args:
        dicom_path (str): _description_
        check (None | int, optional): _description_. Defaults to None.
    
    Returns:
        np.array: _description_

    
`import_segmentation(seg_path: str) ‑> numpy.ndarray`
:   _summary_
    
    Args:
        seg_path (str): _description_
    
    Returns:
        np.ndarray: _description_

    
`main()`
: