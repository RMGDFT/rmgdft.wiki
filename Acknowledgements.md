The RMG source includes [spglib](https://atztogo.github.io/spglib/)[1] for working with crystal symmetries and the [libxc](https://tddft.org/programs/libxc/)[2] library of exchange correlation functionals. The [zfp](https://computing.llnl.gov/projects/floating-point-compression)[3] library is included and used for data compression/decompression while versions of the [LAPACK](http://www.netlib.org/lapack/) and [ScaLAPACK](http://www.netlib.org/scalapack/) libraries are included in order to help simplify the build process on certain platforms. A parallel FFT implementation from [LAMMPS](http://lammps.sandia.gov)[4] is also included.



1. Susi Lehtola, Conrad Steigemann, Micael J.T. Oliveira, and Miguel A.L. Marques, Recent developments in Libxc - A comprehensive library of functionals for density functional theory, Software X 7, 1 (2018)

2. “Spglib: a software library for crystal symmetry search”, Atsushi Togo and Isao Tanaka, https://arxiv.org/abs/1808.01590 (written at version 1.10.4)

3. Lindstrom, Peter. (2014). Fixed-Rate Compressed Floating-Point Arrays. IEEE Transactions on Visualization and Computer Graphics. 20. 10.1109/TVCG.2014.2346458. 

4. S. Plimpton, Fast Parallel Algorithms for Short-Range Molecular Dynamics, J Comp Phys, 117, 1-19 (1995)