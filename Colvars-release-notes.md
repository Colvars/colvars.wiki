The following is a list of all pull requests (PRs) merged into the `master` branch of the Colvars GitHub repository.  Please note that we began using PRs routinely only since about 2019: earlier developments are described by individual commits.

PRs that are specific to certain engines or fix earlier bugs are marked accordingly.  Bugfixes are also back-ported onto maintenance releases of the packages that embed Colvars.










































































































































































































































































































































































































- **2026-12-26** fix: bias energy is 0 for applyBias no in ABF [[#1063](https://github.com/Colvars/colvars/pull/1063)]
- **2026-12-26** Lepton fetch [[#1057](https://github.com/Colvars/colvars/pull/1057)]
- **2026-12-26** Fix/step zero data restart and time/history dependent biases [[#1054](https://github.com/Colvars/colvars/pull/1054)]
- **2026-12-23** Fix the custom function wraparound [[#1052](https://github.com/Colvars/colvars/pull/1052)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-12-22** fix: input error instead of a crash for invalid moving restraints [[#1021](https://github.com/Colvars/colvars/pull/1021)]
- **2026-12-22** Fix raw pointer leaks [[#1014](https://github.com/Colvars/colvars/pull/1014)]
- **2026-12-17** fix: propagate f_cvc_gradient to nested CVCs [[#1047](https://github.com/Colvars/colvars/pull/1047)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-12-17** fix: always load the Molecule* pointer from Node::Object() [[#1038](https://github.com/Colvars/colvars/pull/1038)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-12-16** fix: use volmaps_new_colvar_forces.size() instead of getRequestedGridObjects().size() [[#1044](https://github.com/Colvars/colvars/pull/1044)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-12-16** fix: include <cstdint> to make Colvars compatible with icpx [[#1043](https://github.com/Colvars/colvars/pull/1043)]
- **2026-12-14** Implementation of TABF [[#998](https://github.com/Colvars/colvars/pull/998)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-12-10** Integrate the code currently shared by the GlobalMaster and CUDAGlobalMaster NAMD interfaces [[#914](https://github.com/Colvars/colvars/pull/914)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-12-09** fix: return the error message of a failed CUDAGM script command [[#1030](https://github.com/Colvars/colvars/pull/1030)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-12-08** Fixes suggested by clang-tidy [[#867](https://github.com/Colvars/colvars/pull/867)]
- **2026-12-04** fix: input error instead of a crash for invalid atom groups [[#1020](https://github.com/Colvars/colvars/pull/1020)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2026-12-04** doc: update PR template to include "target engine release(s)" [[#1029](https://github.com/Colvars/colvars/pull/1029)]
- **2026-12-04** build: synchronize the build file changes from NAMD MR !718 [[#1028](https://github.com/Colvars/colvars/pull/1028)]
- **2026-12-03** fix(vmd): send long log lines to VMD in pieces [[#1022](https://github.com/Colvars/colvars/pull/1022)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-12-03** fix(opes): avoid division by zero when the restart frequency is zero [[#1019](https://github.com/Colvars/colvars/pull/1019)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-12-03** ci: Don't build NAMD with AVX512 [[#1024](https://github.com/Colvars/colvars/pull/1024)]
- **2026-11-24** refactor: completely remove static colvardeps [[#925](https://github.com/Colvars/colvars/pull/925)]
- **2026-11-24** doc: build the HTML manuals with LaTeXML [[#996](https://github.com/Colvars/colvars/pull/996)]
- **2026-11-20** fix: make the code compatible with CUDA 11 [[#1006](https://github.com/Colvars/colvars/pull/1006)]
- **2026-11-17** opt: Move error check on PBCs outside of frequently called function [[#1005](https://github.com/Colvars/colvars/pull/1005)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2026-11-17** feat: Let alchLambda use default boundaries [[#1000](https://github.com/Colvars/colvars/pull/1000)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [TinkerHP](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ATinkerHP))
- **2026-11-09** doc: fix errors in the reference manual [[#995](https://github.com/Colvars/colvars/pull/995)]
- **2026-10-30** test: fix the atom mapping of XYZ frames in the stub interfaces [[#985](https://github.com/Colvars/colvars/pull/985)]
- **2026-10-29** build: complete cmakefile for colvartools [[#986](https://github.com/Colvars/colvars/pull/986)]
- **2026-10-27** build: fix the HIP compilation with ROCm 6.x and gfx1030 [[#987](https://github.com/Colvars/colvars/pull/987)]
- **2026-10-23** Refactor NAMD proxy class (preparation for CUDAGM integration) [[#970](https://github.com/Colvars/colvars/pull/970)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-10-22** doc: document groupCoordNum [[#980](https://github.com/Colvars/colvars/pull/980)]
- **2026-10-20** chore: Use GitHub App to obtain token for pushing to master [[#983](https://github.com/Colvars/colvars/pull/983)]
- **2026-10-20** build: fix the compilation of poisson_integrator [[#982](https://github.com/Colvars/colvars/pull/982)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-10-20** Fix the CMake HIP build files for CUDAGM and stub interface [[#973](https://github.com/Colvars/colvars/pull/973)]
- **2026-10-16** Small updates to the devel-tools README file [[#976](https://github.com/Colvars/colvars/pull/976)]
- **2026-10-16** Merge OPES fixes from https://github.com/plumed/plumed2/pull/1463 [[#972](https://github.com/Colvars/colvars/pull/972)]
- **2026-10-14** fix: avoid crash in VMD on MacOS [[#946](https://github.com/Colvars/colvars/pull/946)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-10-14** doc: Add pull request template, including AI-related requirements [[#963](https://github.com/Colvars/colvars/pull/963)]
- **2026-10-12** fix: Fix compilation of library without CUDA-related headers [[#967](https://github.com/Colvars/colvars/pull/967)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-10-09** Check that the restarted step value is consistent with MTS settings [[#961](https://github.com/Colvars/colvars/pull/961)]
- **2026-10-07** Weighted poisson integration [[#872](https://github.com/Colvars/colvars/pull/872)]
- **2026-09-25** fix: make max gradient error accumulation atomic [[#960](https://github.com/Colvars/colvars/pull/960)]
- **2026-09-23** fix: reject the use of "pmf on" without "pmfColvars" [[#959](https://github.com/Colvars/colvars/pull/959)]
- **2026-09-14** Fix the NAMD GM interface and update the CUDAGM build files [[#958](https://github.com/Colvars/colvars/pull/958)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-09-10** Optimize the switching function of coordnum on GPU [[#956](https://github.com/Colvars/colvars/pull/956)]
- **2026-09-05** Support full initialization of volumetric maps within Colvars [[#737](https://github.com/Colvars/colvars/pull/737)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2026-09-04** Optimize the GPU pairlist of the coordnum kernel [[#955](https://github.com/Colvars/colvars/pull/955)]
- **2026-09-03** Optimize the GPU pairlist of the selfcoordnum kernel [[#954](https://github.com/Colvars/colvars/pull/954)]
- **2026-09-01** GPU coordnum [[#940](https://github.com/Colvars/colvars/pull/940)]
- **2026-08-20** test: use -reprod for gmx multisim test [[#952](https://github.com/Colvars/colvars/pull/952)]
- **2026-08-12** refactor: use separate CUDA streams for children of colvardeps and use CUDA events to synchronize the calculations [[#938](https://github.com/Colvars/colvars/pull/938)]
- **2026-08-08** cleanup: Remove now unused proxy PBC distance functions [[#951](https://github.com/Colvars/colvars/pull/951)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS) [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-07-27** test: fix run_tests.sh in GROMACS test suite [[#948](https://github.com/Colvars/colvars/pull/948)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2026-07-27** Handle boundary conditions internally [[#919](https://github.com/Colvars/colvars/pull/919)]
- **2026-07-22** Improve documentation of spinAngle and tilt [[#945](https://github.com/Colvars/colvars/pull/945)]
- **2026-07-20** fix: fix MSVC compilation warning about <stacktrace> [[#941](https://github.com/Colvars/colvars/pull/941)]
- **2026-07-20** fix: correctly implement the wrap function for orientation_angle [[#943](https://github.com/Colvars/colvars/pull/943)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-06-29** Fix vmd metadynamics errors [[#937](https://github.com/Colvars/colvars/pull/937)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-05-22** perf: fix performance regression when using CUDAGM with CPU Colvars [[#934](https://github.com/Colvars/colvars/pull/934)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-05-20** Fix: better test for MTS eABF [[#932](https://github.com/Colvars/colvars/pull/932)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-05-12** refactor: update the implementation of COLVARS_SYNC_WARP on HIP [[#933](https://github.com/Colvars/colvars/pull/933)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-04-29** Update Colvars_traj documentation [[#929](https://github.com/Colvars/colvars/pull/929)]
- **2026-04-22** Add HIP support for the unit tests [[#894](https://github.com/Colvars/colvars/pull/894)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-04-16** Loop over replicas when computing well-tempered metadynamics scaling factor [[#820](https://github.com/Colvars/colvars/pull/820)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-04-02** refactor: remove unused dq0_1 in calc_fit_forces_impl [[#927](https://github.com/Colvars/colvars/pull/927)]
- **2026-03-30** colvars_grid improvements [[#912](https://github.com/Colvars/colvars/pull/912)]
- **2026-03-30** Simplify and optimize coordination numbers [[#909](https://github.com/Colvars/colvars/pull/909)]
- **2026-03-24** fix: fix the compilation of the CUDAGM plugin [[#923](https://github.com/Colvars/colvars/pull/923)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-03-24** fix: Use Lattice::wrap_nearest_delta() for triclinic unit cells in NAMD [[#918](https://github.com/Colvars/colvars/pull/918)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2026-03-24** Refactor: replace static colvarmodule with class member [[#886](https://github.com/Colvars/colvars/pull/886)]
- **2026-03-19** Step up language requirements to C++17 [[#922](https://github.com/Colvars/colvars/pull/922)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2026-02-09** fix: the macros of determining the device code should be reversed [[#917](https://github.com/Colvars/colvars/pull/917)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2026-01-22** Do not require harmonic walls start with nonzero k [[#906](https://github.com/Colvars/colvars/pull/906)]
- **2026-01-13** Fix: Implement numerically safe switching function [[#904](https://github.com/Colvars/colvars/pull/904)]
- **2025-12-17** Fix reinitialization issues when using total forces in NAMD [[#887](https://github.com/Colvars/colvars/pull/887)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-12-16** fix: initialize variable, appease Coverity [[#901](https://github.com/Colvars/colvars/pull/901)]
- **2025-12-12** Implement RMSD on GPU [[#881](https://github.com/Colvars/colvars/pull/881)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-12-05** Warn when discarding state of unknown object [[#893](https://github.com/Colvars/colvars/pull/893)]
- **2025-12-05** Trap floating-point exceptions [[#877](https://github.com/Colvars/colvars/pull/877)]
- **2025-12-05** Copy Colvars CUDA source code to all supported platforms [[#890](https://github.com/Colvars/colvars/pull/890)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-12-04** fix: fix the out-of-bound access in from_simple_string [[#897](https://github.com/Colvars/colvars/pull/897)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-11-26** fix: accept extended Lagrangian colvars in VMD [[#895](https://github.com/Colvars/colvars/pull/895)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-11-26** doc: urge users the importance of specifying names for sub-CVs [[#896](https://github.com/Colvars/colvars/pull/896)]
- **2025-11-21** build: guard the CUDAGM interface by NAMD_CUDA and NAMD_HIP macros [[#888](https://github.com/Colvars/colvars/pull/888)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-11-20** feat: Emphasize Colvars error message in NAMD [[#889](https://github.com/Colvars/colvars/pull/889)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-11-15** fix: fix the typo in using accumulate_cpu_force_kernel [[#883](https://github.com/Colvars/colvars/pull/883)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-11-14** [RFC] Calculate atom groups on GPU [[#826](https://github.com/Colvars/colvars/pull/826)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-11-14** Separate NAMD GlobalMaster and colvarproxy_namd classes [[#803](https://github.com/Colvars/colvars/pull/803)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-10-15** Fix debug gradients recalc gradients [[#868](https://github.com/Colvars/colvars/pull/868)]
- **2025-10-13** Make non-MTS colvars always awake [[#866](https://github.com/Colvars/colvars/pull/866)]
- **2025-09-18** opt: optimize the forces or gradients from q to the fitting group [[#849](https://github.com/Colvars/colvars/pull/849)]
- **2025-09-18** Moving harmonic walls - unify moving restraint logic [[#851](https://github.com/Colvars/colvars/pull/851)]
- **2025-09-05** fix: update the total charge and total mass from AOS to SOA [[#854](https://github.com/Colvars/colvars/pull/854)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-09-05** Remove legacy Makefile support for LAMMPS package [[#853](https://github.com/Colvars/colvars/pull/853)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS))
- **2025-09-05** Fix cut and paste error in dipole_angle gradients [[#856](https://github.com/Colvars/colvars/pull/856)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-08-30** Optimize the calculation of fit gradients and update the documentation (fix #560) [[#839](https://github.com/Colvars/colvars/pull/839)]
- **2025-08-29** Define version numbers outside of headers [[#847](https://github.com/Colvars/colvars/pull/847)]
- **2025-08-27** Add more functional tests and fix a gradient bug in distanceZ [[#838](https://github.com/Colvars/colvars/pull/838)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-08-22** Gradient tests [[#831](https://github.com/Colvars/colvars/pull/831)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-08-21** fix: fix a potential issue of "fit gradients" for non-scalar components with only centering but not rotating [[#824](https://github.com/Colvars/colvars/pull/824)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-08-21** Initialize quaternions to zero, rotations to unity [[#835](https://github.com/Colvars/colvars/pull/835)]
- **2025-08-20** fix: try fixing the orientation sign [[#829](https://github.com/Colvars/colvars/pull/829)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-08-19** fix: fix the gradients of the eigenvector CVC [[#828](https://github.com/Colvars/colvars/pull/828)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-07-30** Account for NAMD's GlobalMasterFrequency in all biases [[#818](https://github.com/Colvars/colvars/pull/818)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-07-25** Documentation for torchann and a minor change [[#822](https://github.com/Colvars/colvars/pull/822)]
- **2025-07-10** fix: fix the NVTX3 library linkage in the NAMD CudaGM interface [[#821](https://github.com/Colvars/colvars/pull/821)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-07-08** Account for NAMD's GlobalMasterFrequency in ABF [[#795](https://github.com/Colvars/colvars/pull/795)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-07-07** Dashboard improvements [[#811](https://github.com/Colvars/colvars/pull/811)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2025-06-27** [RFC] Change the atom group to SOA [[#788](https://github.com/Colvars/colvars/pull/788)]
- **2025-06-26** Support the NAMD CudaGlobalMaster interface on HIP [[#810](https://github.com/Colvars/colvars/pull/810)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-06-10** fix: fix the calculation of bias factor with off-grid hills [[#808](https://github.com/Colvars/colvars/pull/808)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-05-26** Correctly implement parallel OPES [[#794](https://github.com/Colvars/colvars/pull/794)]
- **2025-05-23** Preparation work for Weighted Poisson integration [[#799](https://github.com/Colvars/colvars/pull/799)]
- **2025-05-12** [RFC] Example use of NAMD CudaGlobalMaster interface [[#783](https://github.com/Colvars/colvars/pull/783)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-04-30** fix: synchronize the reduction change from NAMD [[#801](https://github.com/Colvars/colvars/pull/801)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-04-30** Rename m_output_index to output_component in torchANN [[#798](https://github.com/Colvars/colvars/pull/798)]
- **2025-04-29** Add torchANN documentation [[#797](https://github.com/Colvars/colvars/pull/797)]
- **2025-04-18** Custom grids for all biases [[#733](https://github.com/Colvars/colvars/pull/733)]
- **2025-04-08** New tool poisson_integrator_conv [[#752](https://github.com/Colvars/colvars/pull/752)]
- **2025-04-07** Fix restarting lambda-dynamics with NAMD [[#787](https://github.com/Colvars/colvars/pull/787)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-04-05** Fix the NAMD unified reduction [[#775](https://github.com/Colvars/colvars/pull/775)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-03-31** [RFC] Add an option to parallelize the inner loops instead of CVCs [[#780](https://github.com/Colvars/colvars/pull/780)]
- **2025-03-26** Synchronize the changes in tracked LAMMPS files and small bugfix [[#785](https://github.com/Colvars/colvars/pull/785)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2025-03-21** fix: fix the use of Charm++ locks and CkLoop [[#782](https://github.com/Colvars/colvars/pull/782)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-03-10** Avoid error in acos and asin with fast-math [[#776](https://github.com/Colvars/colvars/pull/776)]
- **2025-02-26** Interoperate with alchLambdaFreq in NAMD [[#770](https://github.com/Colvars/colvars/pull/770)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-02-26** Dashboard improvements [[#751](https://github.com/Colvars/colvars/pull/751)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2025-02-25** fix: fix the clang build test failure of OPES [[#773](https://github.com/Colvars/colvars/pull/773)]
- **2025-02-25** fix: clamp the input values of asin and acos in case of fast math on aarch64 [[#768](https://github.com/Colvars/colvars/pull/768)]
- **2025-02-10** fix: use -DCOLVARS_TORCH instead of -DTORCH for NAMD with torchANN [[#766](https://github.com/Colvars/colvars/pull/766)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2025-02-06** Prepare for the change of the NAMD reduction interface [[#732](https://github.com/Colvars/colvars/pull/732)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2024-12-23** Add debug code for the Jacobi failure [[#761](https://github.com/Colvars/colvars/pull/761)]
- **2024-12-19** Lambda-ABF implementation for the NAMD interface [[#649](https://github.com/Colvars/colvars/pull/649)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2024-12-16** min_image fix; Saves long runs from crashes; [[#759](https://github.com/Colvars/colvars/pull/759)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-12-06** Fix indentation of 'Init CVC' message in standard output [[#755](https://github.com/Colvars/colvars/pull/755)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-12-06** Fix MSVC OpenMP issue [[#757](https://github.com/Colvars/colvars/pull/757)]
- **2024-11-22** Add references to new Colvars paper [[#749](https://github.com/Colvars/colvars/pull/749)]
- **2024-11-18** Optimize and simplify the calculation of dihedral gradients [[#750](https://github.com/Colvars/colvars/pull/750)]
- **2024-11-14** enable use of CVs defined by PyTorch neural network models  [[#570](https://github.com/Colvars/colvars/pull/570)]
- **2024-11-13** Optimize the fit gradients [[#729](https://github.com/Colvars/colvars/pull/729)]
- **2024-11-13** Improve detection of hard/mathematical boundaries [[#731](https://github.com/Colvars/colvars/pull/731)]
- **2024-11-11** Enable and test mwABF in GROMACS [[#735](https://github.com/Colvars/colvars/pull/735)]
- **2024-11-08** Report the specific C++ standard at init time, stop warning about C++97/03 [[#740](https://github.com/Colvars/colvars/pull/740)]
- **2024-11-08** Protein-specific coordinates based on index groups [[#666](https://github.com/Colvars/colvars/pull/666)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2024-10-26** Add ConfigList.h in colvarproxy_namd.C [[#743](https://github.com/Colvars/colvars/pull/743)]
- **2024-10-17** Fix undefined behavior when getting the current working directory from std::filesystem [[#728](https://github.com/Colvars/colvars/pull/728)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-10-16** Implementation of OPES in Colvars [[#709](https://github.com/Colvars/colvars/pull/709)]
- **2024-10-15** fix: try to solve #87 for non-scala components [[#713](https://github.com/Colvars/colvars/pull/713)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-10-11** Fix gradients and metric functions of distanceDir [[#724](https://github.com/Colvars/colvars/pull/724)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-10-11** Add patchversion scripting command [[#727](https://github.com/Colvars/colvars/pull/727)]
- **2024-10-05** Integrate multiple-replicas MPI communicator into library, support GROMACS multisim [[#720](https://github.com/Colvars/colvars/pull/720)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2024-09-23** BUGFIX for Segmentation fault in colvarbias_meta::calc_energy() with useGrids off [[#706](https://github.com/Colvars/colvars/pull/706)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-09-17** Import fixes and changes from GROMACS repo [[#718](https://github.com/Colvars/colvars/pull/718)]
- **2024-09-17** Add missing rotation in orientation component [[#715](https://github.com/Colvars/colvars/pull/715)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-08-26** Better handling of faulty configs in Dashboard [[#708](https://github.com/Colvars/colvars/pull/708)]
- **2024-07-27** Fix harmless memory error in standalone tool [[#697](https://github.com/Colvars/colvars/pull/697)]
- **2024-07-05** Do not try accessing LAMMPS proxy object before allocating it [[#701](https://github.com/Colvars/colvars/pull/701)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-06-04** Implement ABMD as a built-in biasing method [[#682](https://github.com/Colvars/colvars/pull/682)]
- **2024-05-28** More robust condition to decide when biases run on thread 0 [[#694](https://github.com/Colvars/colvars/pull/694)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-05-24** Fix restarting mwABF simulations [[#686](https://github.com/Colvars/colvars/pull/686)]
- **2024-05-15** Add Colvars logo [[#692](https://github.com/Colvars/colvars/pull/692)]
- **2024-04-11** Track patch version  [[#681](https://github.com/Colvars/colvars/pull/681)]
- **2024-03-19** Fix initialization of histogram output files and move it to the right place [[#675](https://github.com/Colvars/colvars/pull/675)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-03-14** Stop initializing cvs after atom group init fail [[#674](https://github.com/Colvars/colvars/pull/674)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2024-03-13** Clarify purpose of functions that only handle PDB files anyway [[#673](https://github.com/Colvars/colvars/pull/673)]
- **2024-03-12** Several improvements to colvar component classes [[#643](https://github.com/Colvars/colvars/pull/643)]
- **2024-03-12** More informative XYZ file reading errors [[#650](https://github.com/Colvars/colvars/pull/650)]
- **2024-03-12** Collected ABF improvements [[#615](https://github.com/Colvars/colvars/pull/615)]
- **2024-03-12** Backup files consistently with GROMACS standard [[#670](https://github.com/Colvars/colvars/pull/670)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2024-03-11** Restore Lepton support in GROMACS main branch [[#668](https://github.com/Colvars/colvars/pull/668)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2024-02-23** Dashboard button to load colvars traj [[#660](https://github.com/Colvars/colvars/pull/660)]
- **2024-02-11** Allow empty string as cvc config [[#658](https://github.com/Colvars/colvars/pull/658)]
- **2024-01-16** Allow NumPy-format output for plot_colvars_traj.py [[#648](https://github.com/Colvars/colvars/pull/648)]
- **2024-01-03** Modify the parameters of test 032 so that GPU-resident NAMD is easier to pass [[#645](https://github.com/Colvars/colvars/pull/645)]
- **2023-12-08** Don't strip input state file in GROMACS (pre-2024) [[#642](https://github.com/Colvars/colvars/pull/642)]
- **2023-12-05** Use 64bit integers to store prev timestep [[#640](https://github.com/Colvars/colvars/pull/640)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-12-04** Only distribute biases over threads if they don't need I/O [[#638](https://github.com/Colvars/colvars/pull/638)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-11-29** Push updated documentation through CI jobs [[#636](https://github.com/Colvars/colvars/pull/636)]
- **2023-11-29** Fix OpenMP support in LAMMPS and GROMACS [[#628](https://github.com/Colvars/colvars/pull/628)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS) [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-11-29** Delete redundant manual links [[#635](https://github.com/Colvars/colvars/pull/635)]
- **2023-11-28** Several fixes to documentation [[#623](https://github.com/Colvars/colvars/pull/623)]
- **2023-11-28** New keyword format in documentation [[#634](https://github.com/Colvars/colvars/pull/634)]
- **2023-11-28** Fix MSVC 2022 warning [[#632](https://github.com/Colvars/colvars/pull/632)]
- **2023-11-28** Define programmatically the available CVC types, report them in case of errors [[#629](https://github.com/Colvars/colvars/pull/629)]
- **2023-11-20** Apply @zwpku's fix to colvargid::get_grad [[#622](https://github.com/Colvars/colvars/pull/622)]
- **2023-11-15** Allow using a Colvars input state file instead of binary checkpoint in GROMACS [[#610](https://github.com/Colvars/colvars/pull/610)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2023-11-08** Remove patch for GROMACS source code after GitLab merge [[#620](https://github.com/Colvars/colvars/pull/620)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2023-11-02** Update doc for Tinker-HP [[#614](https://github.com/Colvars/colvars/pull/614)]
- **2023-11-02** Update GROMACS interface files [[#618](https://github.com/Colvars/colvars/pull/618)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2023-10-25** Build HTML doc from within Colvars worktree [[#606](https://github.com/Colvars/colvars/pull/606)]
- **2023-10-23** Unit test for incorrect input [[#609](https://github.com/Colvars/colvars/pull/609)]
- **2023-10-18** fix missing patch for cpt for GROMACS 2023 [[#607](https://github.com/Colvars/colvars/pull/607)]
- **2023-10-17** Switch to Sans Serif font for documentation [[#604](https://github.com/Colvars/colvars/pull/604)]
- **2023-10-13** Only compute virial when requested in Gromacs [[#600](https://github.com/Colvars/colvars/pull/600)]
- **2023-10-12** Use pre-built Tcl 8.6 library from UIUC [[#602](https://github.com/Colvars/colvars/pull/602)]
- **2023-09-27** Merge GROMACS MDModules interface [[#584](https://github.com/Colvars/colvars/pull/584)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2023-09-25** Unformatted (binary) checkpointing [[#558](https://github.com/Colvars/colvars/pull/558)]
- **2023-09-25** Allow redefining outputPrefix in NAMD [[#591](https://github.com/Colvars/colvars/pull/591)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2023-09-21** Reset error code when invoking colvarmodule::reset() [[#589](https://github.com/Colvars/colvars/pull/589)]
- **2023-09-21** Option to run NAMD regtests in GPU-resident mode [[#559](https://github.com/Colvars/colvars/pull/559)]
- **2023-09-21** Initialize integer and floating point members of colvar class [[#590](https://github.com/Colvars/colvars/pull/590)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-09-21** Improve rotation [[#585](https://github.com/Colvars/colvars/pull/585)]
- **2023-09-19** Track date-based CV dashboard versions [[#586](https://github.com/Colvars/colvars/pull/586)]
- **2023-09-19** Improve the NeuralNetwork CV [[#587](https://github.com/Colvars/colvars/pull/587)]
- **2023-09-19** Default param for set_unit_system [[#573](https://github.com/Colvars/colvars/pull/573)]
- **2023-09-15** BAOA integrator for extended Lagrangian dynamics [[#507](https://github.com/Colvars/colvars/pull/507)]
- **2023-09-07** Fix several issues preventing reading state from LAMMPS restart file [[#579](https://github.com/Colvars/colvars/pull/579)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-09-05** Support for GROMACS 2023 [[#562](https://github.com/Colvars/colvars/pull/562)]
- **2023-09-05** Move Python, C_fortran, stubs to misc_interfaces/ [[#572](https://github.com/Colvars/colvars/pull/572)]
- **2023-09-05** Major updates of the arithmetic PCV code [[#564](https://github.com/Colvars/colvars/pull/564)]
- **2023-09-05** Fix #569 and allow mixing scalar and vector CVCs [[#571](https://github.com/Colvars/colvars/pull/571)]
- **2023-08-29** Set CVC description consistently [[#568](https://github.com/Colvars/colvars/pull/568)]
- **2023-08-21** Separate checking the name of the bias from reading its state data [[#556](https://github.com/Colvars/colvars/pull/556)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-08-21** Initialize the list of variables early to restore --list-variables option [[#552](https://github.com/Colvars/colvars/pull/552)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-07-21** Fix gpath simulations after PR #541 [[#555](https://github.com/Colvars/colvars/pull/555)]
- **2023-07-18** Optimize the RMSD calculation [[#541](https://github.com/Colvars/colvars/pull/541)]
- **2023-07-06** fix clang12 warnings [[#547](https://github.com/Colvars/colvars/pull/547)]
- **2023-06-23** Update required C++ language version to C++11 [[#548](https://github.com/Colvars/colvars/pull/548)]
- **2023-06-20** Write the hill trajectory in write_output_files instead of in add_hill and delete_hill [[#545](https://github.com/Colvars/colvars/pull/545)]
- **2023-06-12** Full functional test without back-end [[#539](https://github.com/Colvars/colvars/pull/539)]
- **2023-06-11** Initialize NAMD ID map entry immediately when requesting a new atom [[#537](https://github.com/Colvars/colvars/pull/537)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2023-06-04** Extend support for fix_modify to remaining script API commands [[#418](https://github.com/Colvars/colvars/pull/418)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS))
- **2023-05-03** Add XYZ trajectory reading feature [[#532](https://github.com/Colvars/colvars/pull/532)]
- **2023-05-01** Delete objects quietly, unless explicitly requested via script (including VMD) [[#531](https://github.com/Colvars/colvars/pull/531)]
- **2023-04-21** Allow collecting configuration files and strings before setting up interface [[#526](https://github.com/Colvars/colvars/pull/526)]
- **2023-04-18** Remove unneeded container [[#527](https://github.com/Colvars/colvars/pull/527)]
- **2023-04-17** Fallback to linearCombination when customFunction is missing in customColvar [[#523](https://github.com/Colvars/colvars/pull/523)]
- **2023-04-12** Use iostream::fail() to check for I/O error [[#522](https://github.com/Colvars/colvars/pull/522)]
- **2023-01-31** Set target temperature through a common code path [[#513](https://github.com/Colvars/colvars/pull/513)]
- **2023-01-17** fix Uninitialized variables in GROMACS source tree. [[#512](https://github.com/Colvars/colvars/pull/512)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2022-12-16** colvarbias_reweightaMD::write_output_files() has been called in the main thread. [[#506](https://github.com/Colvars/colvars/pull/506)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2022-11-08** Accept multiple config files from NAMD (preliminary work) [[#502](https://github.com/Colvars/colvars/pull/502)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2022-10-24** Fix cvm not properly destructed in VMD [[#500](https://github.com/Colvars/colvars/pull/500)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2022-09-23** Remember first step of moving restraint [[#486](https://github.com/Colvars/colvars/pull/486)]
- **2022-09-13** Increase the precision of write_multicol [[#497](https://github.com/Colvars/colvars/pull/497)]
- **2022-09-08** Only perform MTS automatic enable/disable for timeStepFactor > 1 [[#496](https://github.com/Colvars/colvars/pull/496)]
- **2022-09-02** Add decoupling option for moving restraints [[#485](https://github.com/Colvars/colvars/pull/485)]
- **2022-08-08** Ensure there are spaces between the fields in the header [[#489](https://github.com/Colvars/colvars/pull/489)]
- **2022-05-24** Fix integer overflow in log_gradient_finite_diff and gradient_finite_diff [[#482](https://github.com/Colvars/colvars/pull/482)]
- **2022-05-14** Speed up plot_colvars_traj and add conversion to pandas dataframe [[#479](https://github.com/Colvars/colvars/pull/479)]
- **2022-05-04** Ignore a keyword if it has content to the left of it (regardless of braces) [[#312](https://github.com/Colvars/colvars/pull/312)]
- **2022-05-04** Add examples of histogram configuration, with and without explicit grid parameters [[#468](https://github.com/Colvars/colvars/pull/468)]
- **2022-05-02** Allow normalizing eigenvector vector components to deal with unit change [[#474](https://github.com/Colvars/colvars/pull/474)]
- **2022-04-14** Fix extended Lagragian CVs in VMD [[#472](https://github.com/Colvars/colvars/pull/472)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2022-04-06** Embedded tcl [[#432](https://github.com/Colvars/colvars/pull/432)]
- **2022-04-01** Better error handling in the initialization of NeuralNetwork CV [[#470](https://github.com/Colvars/colvars/pull/470)]
- **2022-03-15** Support Lepton in GROMACS build [[#461](https://github.com/Colvars/colvars/pull/461)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2022-03-10** Fix #463 using more fine-grained features [[#464](https://github.com/Colvars/colvars/pull/464)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2022-02-18** Add a script in colvartools for extracting the weights and biases from [[#454](https://github.com/Colvars/colvars/pull/454)]
- **2022-02-09** [RFC] New option "scaledBiasingForce" for colvarbias [[#447](https://github.com/Colvars/colvars/pull/447)]
- **2022-02-09** [RFC] Implementation of dense neural network as CV [[#444](https://github.com/Colvars/colvars/pull/444)]
- **2022-01-24** Fix explicit gradient dependency of sub-CVs [[#443](https://github.com/Colvars/colvars/pull/443)]
- **2021-12-21** Persistent bias count [[#442](https://github.com/Colvars/colvars/pull/442)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2021-12-17** Handle biases in VMD Colvars Dashboard [[#438](https://github.com/Colvars/colvars/pull/438)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2021-12-07** Return type of bias from scripting interface [[#437](https://github.com/Colvars/colvars/pull/437)]
- **2021-11-30** Implement OSRW [[#429](https://github.com/Colvars/colvars/pull/429)] (labels: [TinkerHP](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ATinkerHP))
- **2021-11-26** Prevent double-free in linearCombination [[#433](https://github.com/Colvars/colvars/pull/433)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2021-11-26** Patch for Gromacs 2021.X [[#411](https://github.com/Colvars/colvars/pull/411)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2021-11-26** More flexible use of boundaries from colvars by grids [[#434](https://github.com/Colvars/colvars/pull/434)]
- **2021-11-03** More complete documentation for index file format (NDX) [[#428](https://github.com/Colvars/colvars/pull/428)]
- **2021-09-21** Set GMX_VERSION_STRING_OF_FORK while patching when it is available [[#423](https://github.com/Colvars/colvars/pull/423)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2021-08-31** Display energy and atomic force statistics in the Dashboard window [[#397](https://github.com/Colvars/colvars/pull/397)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2021-08-30** Generate citation report while running computations [[#419](https://github.com/Colvars/colvars/pull/419)]
- **2021-08-11** REMD support for Gromacs [[#413](https://github.com/Colvars/colvars/pull/413)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2021-08-11** On-the-fly reweighting of accelerated MD [[#409](https://github.com/Colvars/colvars/pull/409)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2021-08-03** Rebin metadynamics bias from explicit hills when available [[#415](https://github.com/Colvars/colvars/pull/415)]
- **2021-03-25** Fix periodic wrapping of custom CV in colvar::dist2, colvar::dist2_lgrad and colvar::dist2_rgrad. [[#404](https://github.com/Colvars/colvars/pull/404)]
- **2021-03-10** Warn when non-ASCII characters are used in a configuration [[#400](https://github.com/Colvars/colvars/pull/400)]
- **2021-03-09** Fix atom masses not being set after initialization [[#399](https://github.com/Colvars/colvars/pull/399)]
- **2021-03-02** Access atomic data via scripting interface [[#393](https://github.com/Colvars/colvars/pull/393)]
- **2021-01-25** Correct the documentation of apathCV. [[#391](https://github.com/Colvars/colvars/pull/391)]
- **2021-01-19** Implement centerToOrigin [[#387](https://github.com/Colvars/colvars/pull/387)]
- **2020-11-30** Implement the euler angles from the orientation component. [[#383](https://github.com/Colvars/colvars/pull/383)]
- **2020-11-25** Use a t_atoms struct for holding atoms information in proxy [[#384](https://github.com/Colvars/colvars/pull/384)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2020-11-13** Update repo documentation for Gromacs [[#380](https://github.com/Colvars/colvars/pull/380)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2020-10-28** Replace sections of VMD and NAMD user guides with links to GitHub Pages [[#375](https://github.com/Colvars/colvars/pull/375)]
- **2020-10-26** Fix #368 in aspathCV and azpathCV. [[#373](https://github.com/Colvars/colvars/pull/373)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2020-10-26** Enforce and document XYZ file format [[#370](https://github.com/Colvars/colvars/pull/370)]
- **2020-10-22** VMD and internal-frame NAMD volmaps interface [[#366](https://github.com/Colvars/colvars/pull/366)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD) [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2020-10-22** GROMACS documentation fixes [[#371](https://github.com/Colvars/colvars/pull/371)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2020-10-21** Gromacs integration [[#190](https://github.com/Colvars/colvars/pull/190)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2020-09-18** Format code examples with colored background [[#361](https://github.com/Colvars/colvars/pull/361)]
- **2020-07-07** Skip the zero-step also when multiple run commands are executed in sequence [[#357](https://github.com/Colvars/colvars/pull/357)]
- **2020-05-04** Add front-end for volumetric map-based collective variables [[#349](https://github.com/Colvars/colvars/pull/349)]
- **2020-04-24** Load/save state information from/to strings for the module or for individual biases [[#346](https://github.com/Colvars/colvars/pull/346)]
- **2020-04-24** Do not accumulate data at step 0 [[#345](https://github.com/Colvars/colvars/pull/345)]
- **2020-04-10** Support for symmetry permutations of atoms in RMSD [[#344](https://github.com/Colvars/colvars/pull/344)]
- **2020-04-09** Detect new grid parameters [[#341](https://github.com/Colvars/colvars/pull/341)]
- **2020-04-07** Only access the output streams in non-threaded regions [[#338](https://github.com/Colvars/colvars/pull/338)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2020-04-07** Colvars doc update and question regarding including in VMD/NAMD manual [[#327](https://github.com/Colvars/colvars/pull/327)]
- **2020-03-23** Fix incomplete setting of default colvarsRestartFrequency [[#334](https://github.com/Colvars/colvars/pull/334)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2020-03-17** Fix typo [[#333](https://github.com/Colvars/colvars/pull/333)]
- **2020-03-12** Implement reflecting b.c. for ext Lagrangian [[#329](https://github.com/Colvars/colvars/pull/329)]
- **2020-03-12** Convert the input keyword to lowercase in read_state_data_key [[#332](https://github.com/Colvars/colvars/pull/332)]
- **2020-03-10** Show mandatory script arguments as <a> in help [[#330](https://github.com/Colvars/colvars/pull/330)]
- **2020-02-27** Access scripting command database programmatically [[#316](https://github.com/Colvars/colvars/pull/316)]
- **2020-02-26** Allow setting sigma parameter directly for metadynamics [[#325](https://github.com/Colvars/colvars/pull/325)]
- **2020-02-25** Remove default values for lowerWall and upperWall legacy keywords [[#324](https://github.com/Colvars/colvars/pull/324)]
- **2020-02-14** Flexible restart-reading [[#320](https://github.com/Colvars/colvars/pull/320)]
- **2020-01-31** biasActualColvar option to bypass extended-Lagragian for a bias [[#321](https://github.com/Colvars/colvars/pull/321)]
- **2020-01-27** Provide access to select parameters from the CVCs [[#310](https://github.com/Colvars/colvars/pull/310)]
- **2020-01-16** Fix error check when loading an old state file [[#317](https://github.com/Colvars/colvars/pull/317)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2019-12-17** More flexible gradient scale in Dashboard [[#314](https://github.com/Colvars/colvars/pull/314)]
- **2019-12-09** Dashboard: auto-updating atom selections [[#308](https://github.com/Colvars/colvars/pull/308)]
- **2019-12-09** Automated installation of Dashboard files [[#309](https://github.com/Colvars/colvars/pull/309)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2019-12-07** Split off dependency file for NAMD (minimize conflicts between repos) [[#307](https://github.com/Colvars/colvars/pull/307)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2019-12-06** Get current VMD molid from [cv molid] [[#305](https://github.com/Colvars/colvars/pull/305)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2019-12-05** Support different unit systems [[#295](https://github.com/Colvars/colvars/pull/295)]
- **2019-12-05** Allow redefining existing index groups (warn when this happens) [[#302](https://github.com/Colvars/colvars/pull/302)]
- **2019-11-22** bias_energy for ABF [[#294](https://github.com/Colvars/colvars/pull/294)]
- **2019-11-22** Document compilation details that affect features [[#293](https://github.com/Colvars/colvars/pull/293)]
- **2019-11-22** Checking if the number of reference frames < 3 in gpath. [[#298](https://github.com/Colvars/colvars/pull/298)]
- **2019-10-29** Small maintenance improvements [[#289](https://github.com/Colvars/colvars/pull/289)]
- **2019-10-23** Reduce compiler warnings [[#291](https://github.com/Colvars/colvars/pull/291)]
- **2019-10-23** Add tests for geometric path collective variables. [[#271](https://github.com/Colvars/colvars/pull/271)]
- **2019-10-21** Fix reading path file with vector CVCs. [[#288](https://github.com/Colvars/colvars/pull/288)]
- **2019-10-18** Require C++11 for Lepton [[#287](https://github.com/Colvars/colvars/pull/287)]
- **2019-10-14** Fix segfault at deleting CVBasedPath [[#286](https://github.com/Colvars/colvars/pull/286)]
- **2019-10-14** Add CMake recipe for tests [[#285](https://github.com/Colvars/colvars/pull/285)]
- **2019-10-10** Include header in all files rather than patching them upon install [[#283](https://github.com/Colvars/colvars/pull/283)]
- **2019-10-10** Add Makefile useful for compilation tests [[#284](https://github.com/Colvars/colvars/pull/284)]
- **2019-10-09** Parrinello's (arithmetic) pathCV in CV space. [[#274](https://github.com/Colvars/colvars/pull/274)]
- **2019-09-06** Jh fixes [[#282](https://github.com/Colvars/colvars/pull/282)]
- **2019-08-17** Fix race condition when starting a bundle of walkers [[#279](https://github.com/Colvars/colvars/pull/279)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2019-08-05** Fix group2centeronly [[#278](https://github.com/Colvars/colvars/pull/278)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2019-08-03** Update NAMD Make.depends based on C++11-only dependencies [[#277](https://github.com/Colvars/colvars/pull/277)]
- **2019-08-01** Minimize occurrence of file-read errors in multiple-walker metadynamics [[#276](https://github.com/Colvars/colvars/pull/276)]
- **2019-07-23** Better error messages for RMSD [[#272](https://github.com/Colvars/colvars/pull/272)]
- **2019-07-12** Remove output files from .gitignore [[#268](https://github.com/Colvars/colvars/pull/268)]
- **2019-07-12** Document issues with FE from stratified eABF [[#267](https://github.com/Colvars/colvars/pull/267)]
- **2019-07-05** Fix initialization of eigenvector::ref_pos_center [[#264](https://github.com/Colvars/colvars/pull/264)]
- **2019-07-05** Add README about C++11 support [[#266](https://github.com/Colvars/colvars/pull/266)]
- **2019-07-03** Implementation of the geometric path collective variables [[#249](https://github.com/Colvars/colvars/pull/249)]
- **2019-07-02** Ebmeta free doc [[#261](https://github.com/Colvars/colvars/pull/261)]
- **2019-06-06** Corretted bug on multiple walkers metadynamics, pmf included two time… [[#259](https://github.com/Colvars/colvars/pull/259)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2019-04-16** Collect atomic gradients for combination cvcs [[#247](https://github.com/Colvars/colvars/pull/247)]
- **2019-04-15** Fix forces and missing output of runtime histogram for histogramRestraint [[#246](https://github.com/Colvars/colvars/pull/246)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2019-04-12** Fix inconsistency in the sign of the free-energy gradient in writeTISamples [[#248](https://github.com/Colvars/colvars/pull/248)]
- **2019-03-25** Provide accessor to center-of-mass gradient of scalar variables [[#243](https://github.com/Colvars/colvars/pull/243)]
- **2019-03-21** Use 64-bit integers to store simulation step numbers [[#241](https://github.com/Colvars/colvars/pull/241)]
- **2019-03-21** Add Dashboard feature to display cv gradients [[#238](https://github.com/Colvars/colvars/pull/238)]
- **2019-03-20** Write the head of a pmf file [[#240](https://github.com/Colvars/colvars/pull/240)]
- **2019-03-18** Resolve issue #227 by moving deps functions to derived classes [[#236](https://github.com/Colvars/colvars/pull/236)]
- **2019-03-18** Prototype for using fix_modify to forward commands to colvars in LAMMPS [[#216](https://github.com/Colvars/colvars/pull/216)] (labels: [LAMMPS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ALAMMPS))
- **2019-03-18** Allow parsing a keyword repeatedly [[#234](https://github.com/Colvars/colvars/pull/234)]
- **2019-03-15** Fix #226 by unregistering named atom groups [[#233](https://github.com/Colvars/colvars/pull/233)]
- **2019-03-04** Some doxygen comments, remove unused params [[#230](https://github.com/Colvars/colvars/pull/230)]
- **2019-03-03** Emphasize in the doc that keywords are only accepted on new lines [[#229](https://github.com/Colvars/colvars/pull/229)]
- **2019-02-27** Dashboard option to display atoms involved in cvs [[#220](https://github.com/Colvars/colvars/pull/220)] (labels: [VMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AVMD))
- **2019-02-26** Fix: #224 plotting multicomponent colvars [[#225](https://github.com/Colvars/colvars/pull/225)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2019-02-20** Clarify when new-style wall force constants are scaled [[#219](https://github.com/Colvars/colvars/pull/219)]
- **2019-02-12** Added stochastic velcocity rescaling and Lowe Anderson thermostats to NAMD proxy. [[#218](https://github.com/Colvars/colvars/pull/218)] (labels: [NAMD](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3ANAMD))
- **2019-02-07** Parser improvements [[#196](https://github.com/Colvars/colvars/pull/196)]
- **2019-02-07** Fix missing initialization of the CVC base object [[#214](https://github.com/Colvars/colvars/pull/214)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2019-01-17** Extended fix [[#210](https://github.com/Colvars/colvars/pull/210)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2019-01-14** Print group masses and charges only after being updated [[#206](https://github.com/Colvars/colvars/pull/206)]
- **2019-01-08** Add regression test results for dipoleAngle and dipoleMagnitude [[#208](https://github.com/Colvars/colvars/pull/208)]
- **2018-12-21** Split CVC docs into subsections [[#205](https://github.com/Colvars/colvars/pull/205)]
- **2018-12-21** If regtests fail, try lower precision [[#204](https://github.com/Colvars/colvars/pull/204)]
- **2018-12-21** Fix ignored anisotropic cutoff3 for groupCoordNum [[#202](https://github.com/Colvars/colvars/pull/202)] (labels: [bugfix](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3Abugfix))
- **2018-12-21** Compiler fixes [[#203](https://github.com/Colvars/colvars/pull/203)]
- **2018-12-20** Do not integrate extended colvars outside MD [[#201](https://github.com/Colvars/colvars/pull/201)]
- **2018-12-18** Added dipoleMagnitude colvar. Docs updated also. [[#198](https://github.com/Colvars/colvars/pull/198)]
- **2018-12-14** Allow dependency resolution when base's and derivative's features conflict [[#199](https://github.com/Colvars/colvars/pull/199)]
- **2018-11-21** Minimal changes to limit width of HTML doc page [[#189](https://github.com/Colvars/colvars/pull/189)]
- **2018-11-16** Fix several issues with running average and correlation functions [[#194](https://github.com/Colvars/colvars/pull/194)]
- **2018-11-16** Check that the current frame still exists [[#195](https://github.com/Colvars/colvars/pull/195)]
- **2018-10-30** Implement cv save in ABF [[#188](https://github.com/Colvars/colvars/pull/188)]
- **2018-10-29** Documentation improvements [[#185](https://github.com/Colvars/colvars/pull/185)]
- **2018-10-16** Make behavior for pairlists consistent under bias. [[#162](https://github.com/Colvars/colvars/pull/162)]
- **2018-10-15** Documentation improvements [[#183](https://github.com/Colvars/colvars/pull/183)]
- **2018-10-12** Linear bias vector [[#182](https://github.com/Colvars/colvars/pull/182)]
- **2018-09-23** More documentation fixes [[#180](https://github.com/Colvars/colvars/pull/180)]
- **2018-09-17** Document syntax changes from older versions to deal with outdated tutorials [[#178](https://github.com/Colvars/colvars/pull/178)]
- **2018-09-13** State long-term support of old-style walls without deprecating them [[#175](https://github.com/Colvars/colvars/pull/175)]
- **2018-09-08** Warn only, but do not try to fix zero-mass problems [[#174](https://github.com/Colvars/colvars/pull/174)]
- **2018-09-07** Raise error when walls coincide in non-trivial ways [[#173](https://github.com/Colvars/colvars/pull/173)]
- **2018-08-18** Raise error when the same keyword is being used repeatedly [[#170](https://github.com/Colvars/colvars/pull/170)]
- **2018-08-08** Jerome misc [[#167](https://github.com/Colvars/colvars/pull/167)]
- **2018-07-26** Test for PDB flags handling in load_coords [[#165](https://github.com/Colvars/colvars/pull/165)]
- **2018-07-25** Check for matching braces before beginning to parse [[#164](https://github.com/Colvars/colvars/pull/164)]
- **2017-09-05** Umbrella integration-based estimator for eABF [[#124](https://github.com/Colvars/colvars/pull/124)]
- **2017-06-26** Clean up the colvarproxy API [[#122](https://github.com/Colvars/colvars/pull/122)]
- **2017-03-15** Allow colvarscript to process object pointers [[#111](https://github.com/Colvars/colvars/pull/111)]
- **2015-07-21** Cvc off [[#42](https://github.com/Colvars/colvars/pull/42)]
- **2015-03-28** Preliminary GROMACS interface [[#35](https://github.com/Colvars/colvars/pull/35)] (labels: [GROMACS](https://github.com/Colvars/colvars/pulls?q=is%3Apr+label%3AGROMACS))
- **2014-11-10** Removed result<0 gives error for [cv bias abf1 bin] [[#30](https://github.com/Colvars/colvars/pull/30)]
- **2014-10-22** Fixed tests for MW ABF. [[#28](https://github.com/Colvars/colvars/pull/28)]
- **2014-10-21** Manual entries for shared and sharedFreq keywords for shared ABF [[#27](https://github.com/Colvars/colvars/pull/27)]
- **2014-10-21** Added multiple-walker ABF tests.  [[#25](https://github.com/Colvars/colvars/pull/25)]
- **2014-10-21** Added multiple-walker ABF code [[#24](https://github.com/Colvars/colvars/pull/24)]
- **2014-08-07** Adaptive linear bias  [[#18](https://github.com/Colvars/colvars/pull/18)]
- **2013-06-19** Reset masses [[#12](https://github.com/Colvars/colvars/pull/12)]


This page was last updated on: 2026-12-26
