Module src.plot_results
=======================

Functions
---------

    
`main()`
:   

    
`plot_dp(time: numpy.ndarray, dp: numpy.ndarray, id: str) ‑> matplotlib.figure.Figure`
:   _summary_
    
    Args:
        time (np.ndarray): Pressure estimation timepoints
        dp (np.ndarray): Estimated relative pressure curve
        id (str): Name of input dataset
    
    Returns:
        plt.Figure: Pressure trace between two planes over cardiac cycle

    
`plot_seg_skeleton(segmentation: numpy.ndarray, skeleton: numpy.ndarray, skeleton_points, spline) ‑> None`
: