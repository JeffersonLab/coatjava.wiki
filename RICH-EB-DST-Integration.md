The event builder (EB) performs 4 main tasks:
1. Read and organize all the detector information from upstream services
1. Associate tracks and detector responses into particle objects
1. Perform a particle identification scheme on those particle objects
1. Write those particles and their associated detector responses to DST banks

_Integration the RICH into EB requires passing specific information between their software packages, and identifying that data is key._

Inputs:
1.  EB particles as `org.jlab.clas.detector.DetectorParticle` objects 
    - These contain tracks and associated hits from all detectors (except RICH currently)
    - The source code for those classes is in [common-tools/clas-reco/detector](https://github.com/JeffersonLab/coatjava/tree/development/common-tools/clas-reco/src/main/java/org/jlab/clas/detector)
    - _RICH software currently reads bank EB outputs as inputs, like_ `REC::Particle`
2.  The `RICH::tdc` bank
3.  Event vertex and start time (?)

Outputs:
1.  A PID metric for each particle (and hypothesis?) in `REC::Particle`
2.  The associated responses for the `REC::Cherenkov` bank (or its future upgrade)