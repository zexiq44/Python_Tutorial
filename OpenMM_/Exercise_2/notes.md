1 Open VMD and load the structure file simulation.pdb.
a) Does the helical structure of the molecule remain stable over the simulation?
The helical structure remains stable, while the configuration and the position keep changing.

b) Include a figure of the last frame of the simulation in your report.



2 Remove the jumps of molecule accross the boundary, as well as the translational and rotational degrees of freedom.
a) Print the trajectory object for an overview and print the atomic coordinates of the first atom in the second simulation frame.
<mdtraj.Trajectory with 7789 frames, 260 atoms, 13 residues, and unitcells>
[3.0536022 4.662926  3.9863453]

b) Use the method superpose of the trajectory object to fit every frame of the trajectory to a reference structure.

c) Save the fitted trajectory to disk with the save_dcd method of the trajectory object. Include a figure in your report that shows that the fit was successful.



3 RMSF
a) Calculate the RMSF for the trajectory.

b) Plot the RMSF vs. the atom indices as a barplot.



4 RMSD
a) Calculate the RMSD over the trajectory using mdtraj.rmsd with the trajectory both as target and reference.

b) Plot the RMSDs vs. time (in ns) as a time series.

c) Compute a histogram (numpy.histogram) from the backbone RMSD and plot the distribution of RMSD values.



5 Hydrogen bonds
a) Collect hydrogen bond information from the trajectory data using the Wernet-Nilsson scheme.

b) Calculate the frequency with which the bonds are found over the simulation.

c) Include an image in your report showing one or more of these frequent hydrogen bonds. Which of these bonds would you consider most important for the stability of the helix?



6 PCA
a) Plot the dimensionality reduced trajectory in 2D as a scatter plot. Color the markers by the time step and add a colorbar. Can you spot different states in the projection? Optionally, convert the projected trajectory to a probability density (2D histogram) and plot it as a contour plot as well.

