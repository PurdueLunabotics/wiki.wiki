In Cura, select a Makerbot replicator as your printer. I've had good luck using the following gcode as the start and end gcode.

```gcode
; -- start of START GCODE –
M73 P0 (enable build progress)
;M103 (disable RPM)
;G21 (set units to mm)
;M92 X88.8 Y88.8 Z400 E101 ; sets steps per mm for replicator
M92 X92.9229 Y88.8 Z400 E101
G90 (set positioning to absolute)
(**** begin homing ****)
G162 X Y F4000 (home XY axes maximum)
G161 Z F3500 (home Z axis minimum)
G92 Z-5 (set Z to -5)
G1 Z0.0 (move Z to "0")
G161 Z F100 (home Z axis minimum)
M132 X Y Z A B (Recall stored home offsets for XYZAB axis)
(**** end homing ****)
G92 X147 Y66 Z5
G1 X105 Y-60 Z10 F4000.0 (move to waiting position)
(**** start heating ****)
;M140 S{material_bed_temperature_layer_0} ;Start heating bed
M190 S{material_bed_temperature_layer_0} ;Wait for bed to reach temp before proceeding
M104 S{material_print_temperature_layer_0} ;Start heating extruder
M116
G130 X0 Y0 A0 B0 (Set Stepper motor Vref to lower value while heating)
G130 X127 Y127 A127 B127 (Set Stepper motor Vref to defaults)
G0 X105 Y-60 (Position Nozzle)
G0 Z5     (Position Height)
;(**** purge line ****)
G0 X105 Y-60 Z0.3 ; Prepare Purge Line
G1 X-15 Y-60 Z0.3 E20 F2000 ; Purge Line
G0 Z5 X-15 Y-55; Up
G0 X105 Y-55 Z5; Back to start
; -- end of START GCODE –
```

```gcode
; -- start of END GCODE –
G92 Z0
G1 Z10 F400
M18
M104 S0
M140 S0
M73 P100 (end  build progress)
G162 X Y F3000
M18
; -- end of END GCODE –
```

From there, I usually export to a .gcode and put it into OctoPrint which handles the conversion between gcode flavors. Have CURA set to center as origin if using octoprint.

To start a print, I usually put the big binder clips in the back left (facing left) and front left (facing outward) of the print bed. I place the parts in the back right corner of the print bed to avoid hitting the clips, but you will always have to take the top handle off the top of the back left clip to avoid hitting it.

If you hit a clip while printing, re-tension the belts before attempting to print again. https://support.makerbot.com/s/article/Replicator-2-Tightening-the-X-and-Y-Axis-Belts

The following image is my cura profile, rename the extension to .curaprofile :)

![makerbot_cura_profile](https://user-images.githubusercontent.com/33206261/223532672-476de818-d0a8-4a38-9674-c2ca2085ba09.jpg)

Watch the first layer to make sure it would hit clips and you should be good to go.