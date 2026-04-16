The event builder (EB) performs 4 main tasks:
1. Read and organize all the detector information from upstream services
1. Associate tracks and detector responses into particle objects
1. Perform a particle identification scheme on those particle objects
1. Write those particles and their associated detector responses to DST banks

_Integration the RICH into EB requires passing specific information between their software packages, and identifying that data is key._

### Inputs
1.  EB particles
    - as `org.jlab.clas.detector.DetectorParticle` objects 
    - these contain tracks and associated hits from all detectors (except RICH currently)
    - the source code for those classes is in [common-tools/clas-reco/detector](https://github.com/JeffersonLab/coatjava/tree/development/common-tools/clas-reco/src/main/java/org/jlab/clas/detector)
    - _RICH software currently reads bank EB outputs as inputs, like_ `REC::Particle`
1.  The `RICH::tdc` bank
1.  Event vertex and start time?

### Outputs
1.  RICH detector responses associations for the relevant particles
    - as `org.jlab.clas.detector.CherenkovResponse` objects
    - for the `REC::Cherenkov` bank, or its future upgrade
1.  PID metric for the relevant particles
    - multiple hypotheses?

### Notes
1.  RICH is in only 1 or 2 sectors of CLAS, depending on the year
1.  Simple data analysis may warrant some kind of PID masking option
