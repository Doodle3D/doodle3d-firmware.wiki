# Outline of the Wifibox project

Consider this a sketch, including some ideas which might never end up in the final application.

 * Printer driver interface
   Perhaps using the idea of printer/protocol/firmware families can reduce code duplication
   * _for each printer_: implementation of the interface (leaving room for elaborate code, e.g. an S3G implementation)
 * Web interface
   * Doodle3D interface
     ... (suggestions: drawing+shaping interface, management of previous drawings, sharing with other users, etc.)
   * gcode/s3g/... upload interface as well as manual command execution
   * Printing interface (track progress etc.)
     * Called from Doodle3D interface, direct file upload and manual command execution
   * Administration interface (wifi config, printer settings, miscellaneous like for instance usbip)
   * Interface to fetch and upload models from/to services like thingiverse
 * Automatic wifi setup
 * Self-update mechanism
 * Anything else...?

 ## Init script logic
 When the device boots, the init script tries to find any known network. If one is found, it will connect to it, otherwise it switches to AP mode.
IT might be necessary to create a lockfile to prevent accidental reruns (when could this happen?). In this case a mechanism would also be needed to remove the file on shutdown and detect a stale lockfile (e.g. after unclean reboot).

