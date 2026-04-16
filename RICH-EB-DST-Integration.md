The event builder performs 4 main tasks:
1. Read and organize all the upstream detector information
1. Group tracks and detector responses into particles (except for RICH)
1. Perform a particle identification scheme
1. Export the particles and associated information in DST banks

RICH integration must happen somewhere between #1 and #3.  That requires passing specific data between the RICH and EB packages, and identifying that data is key.  What's that data?
1.  EB particles (tracks and associated hits from all detectors)
2.  the `RICH::tdc` bank
3.  event start time(?)


