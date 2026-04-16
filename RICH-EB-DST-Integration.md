The event builder performs 4 main tasks:
1. Read and organize all the upstream detector information
1. Group tracks and detector responses into particles
1. Perform a particle identification scheme
1. Export the particles and associated information in DST banks

RICH integration must happen somewhere between #1 and #3.  That requires passing specific data between the RICH and EB packages, and identifying that data is key.  What's that data?

Inputs:
1.  EB particles, i.e., tracks and associated hits from all (non-RICH) detectors
2.  `RICH::tdc` bank
3.  event vertex and start time (?)

Outputs:
1.  a PID metric for each particle
2.  the hit/cluster/ring associations for the `REC::Cherenkov` bank