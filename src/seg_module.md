Module src.seg_module
=====================

Functions
---------

    
`create_distance_matrix(points)`
:   

    
`find_planes(points, normals)`
:   

    
`greedy_tsp(cost_matrix: numpy.ndarray, start_idx: int = 0) ‑> list`
:   Function that takes inspiration from the classic traveling salesman problem, but implemented with an extremely greedy method.
    An exact solution is far from guaranteed; the outcome is heavily dependent on the starting index. Essentially, each step in the path
    is determined by finding whichever adjacent point is the closest.
    
    Args:
        cost_matrix (np.ndarray): 2D array/matrix that stores the cost (generally some measure of distance) of moving from one point to another.
        start_idx (int, optional): Index of the point to start with. Defaults to 0.
    
    Returns:
        list: Returns the path with the lowest cost.

    
`main()`
:   

    
`plane_drawer(segmentation, spline_points, spline_deriv)`
:   

    
`smooth_skeletonize(segmentation)`
: