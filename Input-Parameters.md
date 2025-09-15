This code uses QuantumEspresso style inputs. Below are description of inputs, and examples <br />
- A section is denoted by &, and comments are # <br />
- Inputs are not case sensitive <br />
- Inputs with multiple numbers are delimited by space <br />
- The code won't check for input titles that are incorrect, so please be careful! <br />

## &CONTROL Section

- **SO = 10.0 0.01 0.01**
  - **Spin orbit coupling (eV)** <br />
    *No defaults* <br />
   Specifies the strength of spin-orbit coupling in electron volts (eV). <br />
   First number is for ligand 2p, second number is for transition metal 3d <br />
   third number is for core-hole state in 3d orbital, if not specified it will be set to the second value.
  
- **SC1 = 1.0 0 0.1**
  - **F<sub>0,1,2</sub> for l = 1**  <br />
  - **or F<sup>0,1,2</sup> for l = 1 (if input values are larger than 1)**<br />
    *No defaults* <br />
  A set of Slater integrals for Ligand 2p orbitals. The first value represents \(F<sub>0</sub>\), the third value are \(F<sub>2</sub>\).  <br /> Same applies to `SC2` and `SC2EX` <br />
  Usually F<sub>odd_number</sub> is not allowed. <br />
  See [M. Haverkort's thesis](https://arxiv.org/pdf/cond-mat/0505214) for calculated slater integrals using Hartree-Fock method.

- **SC2 = 4.5 0 0.189453 0 0.013078**
  - **F<sub>0,1,2,3,4</sub> for l = 2**    <br />
  - **or F<sup>0,1,2,3,4</sup> for l = 2 (if input values are larger than 1)** <br />
    *No defaults* <br />
  A set of Slater integrals for transition metal 2p orbitals, representing \(F<sub>0</sub>\), \(F<sub>2</sub>\), and \(F<sub>4</sub>\) values. 

- **SC2EX = 4.5 0 0.202367 0 0.013981**
  - **F<sub>0,1,2,3,4</sub> for l = 2**  
  - **or F<sup>0,1,2,3,4</sup> for l = 2 (if input values are larger than 1)** <br />
    *No defaults* <br />
  Similar to `SC2`, but this set of parameters represents the exchange Slater integrals for \(l = 2\) in the core-hole state.

- **FG = 4.5 4.315 5.807 2.454**
  - **F<sup>0</sup>,G<sup>1</sup>,F<sup>2</sup>,G<sup>3</sup>**  
    *No defaults* <br />
  Represents a set of values for the \(F\) integrals used core-hole valence-hole Coulomb interaction.

- **HFscale = 1.0**
  - **Hartree-Fock scaling factor**  
    *default = 1.0* <br />
  Defines the scaling factor for the `SC2` and `SC2EX`.

- **CF = 0 0 1.2 1.2 1.2**
  - **Crystal field splitting parameters**  
    *No defaults* <br />
  Defines the crystal field parameters *in hole language* <br />
  In order: d<sub>x<sup>2</sup>_y<sup>2</sup></sub>, d<sub>z<sup>2</sup></sub>, d<sub>xy</sub>, d<sub>xz</sub>, d<sub>yz</sub>

- **tpd = 0.6**
  - **Hopping parameter between transition metal and ligand (eV)**  
    *No defaults* <br />
  Represents the hopping parameter \(t<sub>pd</sub>\) between a transition metal and its ligand in electron volts.

- **tpp = 0**
  - **Hopping parameter between ligands (eV)**  
    *No defaults* <br />
  The hopping parameter \(t<sub>pp</sub>\) between ligands, defined in electron volts.

- **MLCT = 3.5**
  - **Metal-to-ligand charge transfer energy (eV)**  
    *No defaults* <br />
  Specifies the energy related to metal-to-ligand charge transfer. <br />
  If `EFFDEL = False`, then the raw value is inserted in the Hamiltonian
  If `EFFDEL = True`, then the code will calculate the value in the Hamiltonian, where `EFFDEL` = E(d<sup>n</sup>) - E(d<sup>n-1</sup>L)

- **EFFDEL = True**
  - **Use effective delta or not**  
    *default = True* <br />
    See `MLCT`

- **tpdzr = 1**
  - **Hybridization strength between d<sub>z<sup>2</sup></sub> and p<sub>xx</sub>, p<sub>yy</sub> orbitals**  
    *default = 0.25* <br />
  This value should be set to 0.25 of `tpd` <sup>[1](https://books.google.com/books?hl=en&lr=&id=4jQOBwFFq2cC&oi=fnd&pg=PP1&dq=electronic+structure+harrison&ots=SmCuGMaBzh&sig=D9Apiguh6NdiNHQuwhgk46XHlBw#v=onepage&q=electronic%20structure%20harrison&f=false)</sup> if there is apical oxygen <br />
  If no apical oxygen, then 1 might be better (Unless you are modeling cuprates, for example). <br />
  See `&CELL`, `Coordination` <br />
  [1]: Harrison, W. A. (2012). Electronic structure and the properties of solids. Ch. 19

- **sigpi = 0.5**
  - **Bonding strength ration between sigma and pi bonds**  
    *defaults = 0.5* <br />
   Modifies the value of `tpp` depends on the bond.

- **DIAG = 4**
  - **Diagonalization method selector**  
    *defaults = 2* <br />
    - `diag = 1`: DGEES
    - `diag = 2`: DSYEV, default if matrix size <= 2000
    - `diag = 3`: DSYEVR
    - `diag = 4`: ARPACK, default if matrix size >= 100000, requires `EXNEV` and `GSNEV`

- **GSNEV = 10**
  - **Ground state eigenvalues**  
  Only matters if `diag = 4`

- **EXNEV = 10**
  - **Excited state (Core-hole) eigenvalues**  
  Only matters if `diag = 4` <br />
  In the case for `diag = 4` and `solver = 4`, users can set EXNEV <= 0 to skip diagonalization of core-hole state

- **OVERWRITE = True**
  - **Overwrite photon file**  
    *default = False* <br />
  If set to `True`, allows overwriting of existing photon files in the directory.

---

## &CELL Section

- **Coordination = "Square Planar"**
  - **Coordination geometry, string closed by quotation marks**  
    *default = ""* <br />
  Defines the coordination geometry of the atomic sites, if empty then no ligand is chosen <br />
  User can define their own cluster at cluster.hpp and hilbert.cpp::assign_cluster <br />
  Also see `HYBMAT` for custom hybridization matrix <br />
    - `coordination = "" or "none" or "ion"`: Only transition metal
    - `coordination = "square planar" or "sqpl"`: one oxygen per x & y direction
    - `coordination = "octahedral" or "oct"`: one oxygen in x & y & z direction

- **Sites = 1**
  - **Number of atomic sites**  
    *default = 1* <br />
  Anything beyond 1 is not yet tested.

- **Holes = 3**
  - **Number of holes**  
    *default = none* <br />
  Defines the number of holes in the system.

- **HYBMAT = ""**
  - **Custom hybridization matrix, input with filepath**  
    *default = ""* <br />
  See tmat-example.txt for example and how to use.
---

## &PHOTON Section

- **XAS = true**
  - **X-ray absorption spectrum flag**  
    *default = false* <br />
  If set to `true`, computes the X-ray absorption spectrum (XAS).

- **RIXS = true**
  - **Resonant inelastic X-ray scattering flag**  
    *default = false* <br />
  If set to `true`, computes the resonant inelastic X-ray scattering (RIXS) spectrum.

- **pvin = 1 1 1**
  - **Polarization vector for incident photons**  
    *default = 0 0 0* <br />
  Defines the polarization vector for incident photons. 
- **pvout = 1 1 1**
  - **Polarization vector for outgoing photons**  
    *default = 0 0 0* <br />
  Defines the polarization vector for outgoing photons.

- **epsloss = 0.1**
  - **Broadening in the loss energy direction (eV)**  
    *default = 0.1* <br />
  Specifies the energy loss in the RIXS spectrum in electron volts.

- **epsab = 0.1**
  - **Broadening in the absorption energy direction (eV)**  
    *default = 0.1* <br />
  Specifies the energy absorption width in electron volts.

- **solver = 4**
  - **Solver method**  
    *default = 1* <br />
    - `solver = 1`: Evaluate matrix element exactly, output *exact* peaks in XAS & RIXS
    - `solver = 2`: Evaluate Kramers-Heisenberg Normally, outputs a matrix nedos * nedos
    - `solver = 3`: Do both 1 and 2
    - `solver = 4`: Iterative method. XAS will use Continued Fraction Expansion (CFE). RIXS uses BiCGStab + CFE
   4 is highly recommended for (fake) parallelization over incident energies and polarizations for large problems

- **niterCFE = 100**
  - **Number of iterations in Continued Fraction Expansion**  
    *default = 150* <br />
   Specify the number if `solver = 4`, see [this publication](https://link.aps.org/doi/10.1103/PhysRevLett.59.2999) for the algorithm

- **CGTOL = 1e-10**
  - **Residual convergence parameter for BiCGStab**  
    *default = 1e-8* <br />
   Specify the number if `solver = 4` and RIXS is enabled. <br />
   **Important:** This is specifically the **squared norm** of the residual vector <br />
   *TODO: Jacobi preconditioner doesn't seem to work well here, any other options..?* <br />

- **precond = 0**
  - **Preconditioners for conjugate gradient algorithm**  
    *default = 0* <br />
    - `precond = 0`: No preconditioner will be used
    - `precond = 1`: Supply the solved vector from previous incident energy as initial guess. This can be used for very dense RIXS calculations, but not well benchmarked/tested.

- **Edge = L**
  - **Absorption edge**  
    *default = None* <br />
  Specifies the absorption edge to be used in the XAS or RIXS calculations. <br />
    - `edge = L`: performs absorption on transition metal *L* edge
    - `edge = K`: performs absorption on all ligand *K* edge

- **NEDOS = 2000**
  - **Number of energy bins**  
    *default = 1000* <br />
  Defines the number of bins for either the XAS or RIXS calculation, depending on `solver` selection

- **AB = -25 25**
  - **Energy range (eV)**  
    *default = -20 20* <br />
  2 values, Specifies the absorption energy range for XAS.

- **ABMAX = 30**
  - **energy range for absorption energy**  
    *default = -1* <br />
  Sets absorption energy range, starting from the lowest excitation energy  <br />
  overrides the `AB` value. If `abmax = -1` then this option is disabled

- **INCIDENT = -1 1 2**
  - **Incident energy for RIXS**  
    *default = 0 0 0* <br />
  This is specifically for `solver = 4` <br />
    -If the 3<sup>rd</sup> value >= 0, then the <u>inputs</u> are: E<sub>min</sub>, E<sub>max</sub>, number of points <br />
    -If the 3<sup>rd</sup> value = -1, then the code will automatically determine the starting point of the incident energy to the first excitation. <u>Inputs</u>: energy range, number of points, -1
- **EM = 8**
  - **Maximum energy loss (eV)**  
    *default = 15* <br />
  Sets the maximum energy loss in electron volts RIXS calculation.

- **CROSS = FALSE**
  - **Cross polarization for RIXS** <br />
    *default = false* <br />
  Enables or disable cross polarization for RIXS calculation