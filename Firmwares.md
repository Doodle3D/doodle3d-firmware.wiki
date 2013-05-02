# Firmware variants

* Sprinter
* Marlin (forked from Sprinter)
  g-code and m-code
* Jetty (forked from Marlin?)
* Sailfish / G3firmware
  s3g
  Uses s3g/x3g which requires substantial recoding of g-code. Several implementations:
  - https://github.com/makerbot/ReplicatorG (java)
  - https://github.com/makerbot/s3g (python)
  - https://github.com/cbiffle/s3g-toolkit (C++, attempts to convert s3g files into s3g command streams)
* Repetier
  Supports regular g-code as well as a binary encoded variant which can be translated directly.



  ---
http://www.reprap.org/wiki/List_of_Firmware
sprinter <- marlin <- jetty
	marlin vs sprinter: https://github.com/ErikZalm/Marlin (extra gcodes)
sailfish (s3g?)
sprinter
repetier
	binair+gcode (https://github.com/repetier/Repetier-Firmware/blob/master/Repetier/repetier%20communication%20protocol.txt)
