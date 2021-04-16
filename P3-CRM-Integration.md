Steps for integration into samxx:
1. Identify why ice_fall is performed before micro_proc in sam (Kyle will talk to Mikhial O.)
  * Kyle theorizes it's because of AB + MPDATA
  * Walter theorizes it's because of micro effects on liquid-ice static energy. (This was likely debunked though)
2. Find the ideal way to get P3 source code into E3SM (Walter will talk to Peter C.)
3. Create a CRM-facing interface layer on top of P3 source code to transform to / from SCREAM "pack" data structures
  * This will differ between SAM and PAM with potential common files as well.
4. Identify terms to couple to E3SM, and work on the E3SM-facing interface layer
