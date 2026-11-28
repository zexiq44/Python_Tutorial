1. Inspect the system

a) Count the No. of residues and atoms.
    Atom count =  5200
    Residue count =  {'A': 13}

b) Copy the atom definitions for the 2nd amino acid residue.
    ATOM     22  N   LYS A   2      -7.295   3.130  -0.024  1.00  0.08           N
    ATOM     23  CA  LYS A   2      -6.396   2.084  -0.500  1.00  0.07           C
    ATOM     24  C   LYS A   2      -6.593   0.793   0.291  1.00  0.08           C
    ATOM     25  O   LYS A   2      -6.656   0.809   1.521  1.00  0.09           O
    ATOM     26  CB  LYS A   2      -4.934   2.531  -0.384  1.00  0.08           C
    ATOM     27  CG  LYS A   2      -4.546   3.653  -1.334  1.00  0.11           C
    ATOM     28  CD  LYS A   2      -3.114   4.126  -1.099  1.00  0.12           C
    ATOM     29  CE  LYS A   2      -3.033   5.105   0.061  1.00  0.62           C
    ATOM     30  NZ  LYS A   2      -3.301   4.453   1.372  1.00  1.15           N
    ATOM     31  H   LYS A   2      -6.928   3.882   0.486  1.00  0.19           H
    ATOM     32  HA  LYS A   2      -6.625   1.895  -1.537  1.00  0.09           H
    ATOM     33  HB2 LYS A   2      -4.750   2.865   0.626  1.00  0.10           H
    ATOM     34  HB3 LYS A   2      -4.298   1.682  -0.589  1.00  0.10           H
    ATOM     35  HG2 LYS A   2      -4.633   3.296  -2.350  1.00  0.13           H
    ATOM     36  HG3 LYS A   2      -5.218   4.485  -1.184  1.00  0.12           H
    ATOM     37  HD2 LYS A   2      -2.484   3.270  -0.879  1.00  0.56           H
    ATOM     38  HD3 LYS A   2      -2.756   4.613  -1.994  1.00  0.49           H
    ATOM     39  HE2 LYS A   2      -2.043   5.536   0.080  1.00  1.15           H
    ATOM     40  HE3 LYS A   2      -3.759   5.890  -0.097  1.00  1.06           H
    ATOM     41  HZ1 LYS A   2      -2.685   3.624   1.493  1.00  1.67           H
    ATOM     42  HZ2 LYS A   2      -4.292   4.147   1.422  1.00  1.71           H
    ATOM     43  HZ3 LYS A   2      -3.118   5.123   2.147  1.00  1.58           H
    ATOM     22  N   LYS A   2      -7.310   3.128  -0.144  1.00  0.08           N
    ATOM     23  CA  LYS A   2      -6.393   2.074  -0.566  1.00  0.07           C
    ATOM     24  C   LYS A   2      -6.641   0.781   0.205  1.00  0.08           C
    ...
    ATOM     41  HZ1 LYS A   2      -2.731   3.567   1.579  1.00  1.67           H
    ATOM     42  HZ2 LYS A   2      -4.324   4.127   1.498  1.00  1.71           H
    ATOM     43  HZ3 LYS A   2      -3.141   5.057   2.268  1.00  1.58           H
    Number of atoms in residue 2 =  440

c) In VMD, how many structures are contained in the file?
    20

d) Background colour white, remove axis icon;
    visualise peptide in NewCartoon, coloured by secondary structure;
    visualise the side chain in Licorice, coloured by chemical element;
    save the image.
    saved as vmd.png.

e) What is the total charge of the peptide?


2. Prepare the structure

a) Investigate the topology attribute.
    <Topology; 1 chains, 13 residues, 260 atoms, 259 bonds>

b) Create a forcefield object using AMBER 14SB force field and TIP3P water.

c) Put the molecule in a cubic water box with 1nm to the borders and neutralize the system.

d) Save and show modified pdb file in VMD.
    saved as vmdsolvated.png


3. Set up

a) Create a system object with H-bonds constraints, and choose PME for nonbonded interactions (cutoff 1 nm).

b) Add an Andersen thermostat at T = 300 K, coupling rate = 1 / ps

c) Set a simulation object with Verlet integrator, timestep = 2 fs, platform = "CPU".

d) Add positions of solvated molecule to the context.


4. Energy minimisation

a) Minimise the energy and save the new positions to min.pdb.

b) Open the structure in VMD and compare with before.


5. Equilibration

a) Add a state reporter that reports potential E, total E, temperature in every ps.

b) Run the simulation.

c) Plot energies against time step.

d) Plot temperature against time step.

e) Save current state.


6. Production

a) Load the state of eq system into simulation object.

b) Reset and add a state reporter that reports potential E to a .log file every 10 ps;
    Add a structure reporter that saves the atom positions to a .pdb file every 10 ps.

c) Open the .pdb file in VMD and compare with the minimised conformation.