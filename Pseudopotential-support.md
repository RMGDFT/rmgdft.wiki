# Internal pseudo potentials
RMG is normally built with internal pseudo potential support enabled which provides three sets of pseudo potentials compiled into the executable file. These are the [GBRV 1.5](https://www.physics.rutgers.edu/gbrv/) ultrasoft pseudo potentials, the [PseudoDojo]http://www.pseudo-dojo.org/) ONCV stringent pseudo potentials and the [SG15](http://www.mat-simresearch.com/) pseudo potentials generated using the ONCVPP code available at the link. The SG15 variatns are the default and are suitable for a wide range of problems. No additional action is required in order to use the SG15 potentials. The GBRV potentials may be selected by adding the following line to your input file.

internal_pseudo_type="ultrasoft"
while the PseudoDojo potentials may be selected by adding the line
internal_pseudo_type="nc_accuracy"

# External pseudo potentials
Some types of calculations may require pseudo potentials with specific features not provided by the GBRV potentials. These include spin-orbit calculations, semi-local form and hybrid/exact exchange which the current version of RMG only implements for norm conserving potentials. These may be specified in the input file and RMG currently supports both the [UPF v2.0.1](http://www.quantum-espresso.org/pseudopotentials/unified-pseudopotential-format) and the [XML format](http://www.quantum-simulation.org/schemas/species.xsd).

# Semi-local pseudo potentials
As of version 4.1.0 RMG supports a semi-local pseudo potential implementation. Semi-local is useful for certain specific types of calculations but is normally much slower than a fully non-local implementation. If an input pseudopotential contains the necessary information to generate the a semi-local representation it can be enabled in RMG using by setting the input flag use_bessel_projectors="true".