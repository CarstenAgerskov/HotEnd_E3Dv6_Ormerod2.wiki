<img src="images/IMG_20151222_185251.jpg" width="300" align="right">
<img src="images/OpenSCADModelComplete.jpg" width="300" align="right">

## E3D-v6 on Ormerod 2

This wiki page describes how I mounted a E3D-v6 HotEnd on my Ormerod 2 printer. References to the model files for the mount are included.
The description cover a E3D-v6 mount and a cooling fan for cooling the print, but it is possible to edit the OpenSCAD model files to remove the cooling fan duct fitting, or change it. 
The hot end cooling fan and duct supplied by E3D is always used. Assembly and re-configuration of printer software are explained.
This document is made available under <a href="https://github.com/CarstenAgerskov/HotEnd_E3Dv6_Ormerod2/blob/master/LICENSE.md">CC0 1.0 Universal license</a>

####Tools Needed
* Screwdrivers, allen keys or whatever fits the screws.
* 2 Adjustable spanners
* 3 mm drill
* Cable cutter
* Plier
* Hot air gun

#### Things to buy
List of items
* E3D-v6 HotEnd Full Kit - 1.75mm Universal (with Bowden add-on) (12v) (or E3D-v6 HotEnd Full Kit - 1.75mm Universal and some PTFE tube)
* Molex connector, depending on your printer version. My printer use one 2×3 female crimp socket, but other versions use two 2×2 socket 
* Brass Bowden start, Ormerod 2 part no. 106.1 (or reuse the existing)
* 2 pcs M3x30mm cap head screws
* 2 pcs M3x12mm cap head screws
* 2 pcs M3 nuts
* Several cable ties

List of items for print cooling fan (optional): 
* 3 cm 12 v fan
* 1 pcs M3 nuts
* 1 pcs M3x20mm
* 2 pcs M3x8mm (May have to be longer depending on the fan, nut and washers may be needed depending on the fan)
* Thin wire for extending the fan power wires may be neccesary

####Things to print
<table> 
	<tr>
		<td>
			<img src="images/IMG_20151228_081152.jpg" width="200"> <img src="images/IMG_20151228_101920.jpg" width="200">
			_________________
		</td>
		<td>
			Print the mount for the E3D-v6 and optionally fan duct for the print cooling fan, STL files <a href="https://github.com/CarstenAgerskov/HotEnd_E3Dv6_Ormerod2/blob/master/stl">here</a>.
			The STL files are the E3D-v6 mount <b>with</b> fitting for the cooling fan duct, and the fan duct itself.
			<br>
			A snug fit for the E3D-v6 is needed. The STL file will probably work, but if not, the dimensions can be changed in Openscad by changing the parameters in "module jhead()" in file <a href="https://github.com/CarstenAgerskov/HotEnd_E3Dv6_Ormerod2/blob/master/OpenSCAD/JheadMount.scad">JheadMount.scad</a>. 
			After changing the parameters, render the model pressing F6, and export as STL in the File menu.
			<ul>
				<li>If the distance between the upper and the lower ring is too tight, increase the parameter jheadHAdj</li>
				<li>If the larger ring is too small, increase the parameter jheadRAdj1</li>
				<li>If the middle ring is too small, increase the parameter jheadRAdj2</li>
			</ul>
			Ideally, the parameters above should be 0, but since printed perimeters have a thickness, and probably other factors as well, holes print smaller than the model. 
			<br><br>
			OPTIONAL: If you don't want the cooling fan, and don't want the fitting for the cooling fan on the hot end mount, 
			you can remove it by changing the OpenSCAD file <a href="https://github.com/CarstenAgerskov/HotEnd_E3Dv6_Ormerod2/blob/master/OpenSCAD/JheadMount.scad">JheadMount.scad</a>
			<ul>
				<li>Change rightSideX=8 to rightSideX=0</li>
				<li>Remove the line: translate([22,27,0]) coolingDuctArm(); // remove this line to remove the cooling duct arm</li>
			</ul>
			After changing the parameters, render the model pressing F6, and export as STL in the File menu.
			<br><br>
			I printed my mount and fan duct using Taulman t-glase. It has a higher Tg (78 C) than PLA, I don't know if that makes a difference in this application.
		</td>
	</tr>
</table>

####Assembly steps

<table> 
	<tr>
		<td>
			_________________
		</td>
		<td>
			Assemble the E3Dv6 as desribed in the <a href="http://wiki.e3d-online.com/wiki/E3D-v6_Assembly">E3D documentation</a>. But don't cable-tie all cables together just yet, and don't do the sections "Configure Firmware", "PID Tuning" and "Final Tightening". We will do that later.
			Print the mount and optional fan duct, as described in the previous section.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151222_185251.jpg" width="200">
			_________________
		</td>
		<td>
			If the holes for the screws are too tight, make them larger using a 3 mm drill. 
			Do not drill, but turn the drill into the hole by hand, and pull it out whithout rotating it. 
			You may have to do that in several small steps for each hole. I think the easiest way is to clamp the drill in a vise.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151228_082627.jpg" width="200">
			_________________
		</td>
		<td>
			Without mounting the E3D-v6, use the screws to pull the nuts into the mount. Remove the screws and the nuts should stay in.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151222_215035.jpg" width="200">
			<img src="images/IMG_20151222_215131.jpg" width="200">
			_________________
		</td>
		<td>
			Mount the E3D-v6 in the mount. If you use the mount with the fitting for the cooling fan duct, 
			the E3D-v6 cooling fan - supplied by E3D - should sit at the opposite side to the fitting. 
			Use cable ties to fix the cables to the mount. 
			If you fix the cables eyes on the small part of the mount, it is easy to remove and remount the E3D-v6 later, when the large part of the mount is fixed on the printer. 
			The small part of the mount come off with the E3D-v6.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151222_223051.jpg" width="200">
			_________________
		</td>
		<td>
			Cut the wires at a suiatible length, and assemble the molex connector. 
			<br>
			Depending which hot end you are replacing, refer to Ormerod 2 <a href="https://reprappro.com/documentation/ormerod-2/hot-end-assembly/">Hot end assembly</a>
			or <a href="https://reprappro.com/documentation/ormerod-2/hot-end-assembly-quick-set/">Hot end assembly – Quick-set</a>.
			The "Wiring diagram" section shows the connections.
			<br>
			Take care to get the connections right, <b>wrong connections may damage the eletronics. Read the warnings in the Ormerod 2 documentation.</b>
			<br>
			Example: For the "normal" mount, a 2x3 molex connector is used.   
			<ul>
				<li>The hot end fan supplied by E3D is connected to F+ (fan red wire), F- (fan black wire). (F+ and F- is 12V always on)</li>
				<li>The thermistor is connected to the two Th pins, no polarity.</li>
				<li>The heater is connected to H+ and H-, no polarity.</li>
			</ul>
			Save the wires you cut off the E3D-v6 cooling fan, The wires, and the attached small connector, can be used later for the print cooling fan, if you don't have the "Quick-set" hot end.
		</td>
	</tr>
	<tr>
		<td>
			_________________
		</td>
		<td>
			This step is the "Configure Firmware" step. To configure the printer for the new thermistor, a change is needed in the file sys/config.g on the SD card in the printer. 
			In this file there should be a M305 command. It may be commented out, i.e. preceeded by a ";", in that case remove the semi-colon.
			The parameters in the command depends on the resistor on the Duet board in the printer. 
			Check the Ormerod 2 documentation to find out which resistor you have <a href="https://reprappro.com/documentation/commissioning-introduction/commissioning-duet/#Identifying_if_you_have_a_82161K8217_or_821647K8217_Duet_PCB">here</a>.
			For the 1K ohm resistor the command is:
			<br>
			`M305 P1 T100000 R1000 B4267`
			<br><br>
			For the 4.7K ohm resistor the command is:
			<br>
			`M305 P1 T100000 R4700 B4267`
			<br><br>
			If you send the g-code above on the printer user interface, and the temperature "jumps", it is probably because the wrong R value is used.
			To edit the files on the SD card, either remove the card form the turned off printer, and insert it in a PC for editing. 
			Or, if you have an exact copy of the file on the PC, you can change that and upload it the using the printers web interface.
		</td>
	</tr>
	<tr>
		<td>
			_________________
		</td>
		<td>
			In my case, the "PID Tuning" step in the <a href="http://wiki.e3d-online.com/wiki/E3D-v6_Assembly">E3D documentation</a> was not nessesary. 
			The existing PID settings seems to work. The Ormerod 2 does not support the M303 command, to set the PID parameters manually it seems that M301 can be used. 
			However, the print cooling fan I am currently using is quite weak, but when it turns on, the temperature drops arount 2.5 C, then slowly gets back to the pre set value. 
			When the hot end heats up without the print cooling fan, it ends up about 2 C too high, then drops slowly to the pre set value.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151222_223051.jpg" width="200">
			_________________
		</td>
		<td>
			To test the hot end, and do the "Final Tightening" step, you don't have to mount the hot end on the printer. 
			Turn off the printer, disconnect the old hot end, and connect the E3D-v6 hot end instaed. Place the new mount with the hot end fixed on the bed. 
			If something dows not work, it is easy to switch back to the old hot end. Make sure <b>NOT</b> to move any of the printers axes in this phase. 
			<ul>
				<li>Turn the printer on.</li> 
				<li>Check that the hot end cooling fan is running.</li>
				<li>Enable the hot end (send the `T0` command, if you only have this hot end)</li>
				<li>Using the web interface, set the temperature to 170 C, and check that the temperature raise to that level. Then both the heater and the termistor is working.</li>
				<li>Now do the "Final Tightening" described in the <a href="http://wiki.e3d-online.com/wiki/E3D-v6_Assembly">E3D documentation<a></li>
				<li>Set the temperature to 0 and allow the hot end to cool down.</li>
				<li>Turn off the printer</li>
				<li>Disconnect the hot end</li>
			</ul>
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151223_152230.jpg" width="200">
			<img src="images/IMG_20151223_152256.jpg" width="200">
			<img src="images/IMG_20151223_152435.jpg" width="200">
			<img src="images/IMG_20151223_152527.jpg" width="200">
			_________________
		</td>
		<td>
			Remove the existing hot end. 
			The procedure depends on which hot end is fitted, it is the reverse steps described in the Ormerod 2 documentation 
			<a href="https://reprappro.com/documentation/ormerod-2/hot-end-assembly/">Hot end assembly</a> 
			or <a href="https://reprappro.com/documentation/ormerod-2/hot-end-assembly-quick-set/">Hot end assembly – Quick-set</a>.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151223_154906.jpg" width="200">
			_________________
		</td>
		<td>
			Remove the E3Dv6 hot end from the mount. If the cable ties is on the small part on the mount, the part to be mounted on the printer is now free.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151223_162228.jpg" width="200">
			_________________
		</td>
		<td>
			Using the two M3x12mm screws, fix the mount to the x-carriage. Use the same holes and nuts as for the old hot end. 
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151223_163233.jpg" width="200">
			_________________
		</td>
		<td>
			Mount the E3D-v6 using the two M3x30mm screws. Connect the hot end with the Molex connector. 
			Move the hot end to the X axis end stop, make sure no cables are stuck when the x-carriage is at the end stop, it could preventing homing of the X-axis. 
			Make sure the x-carriage can move freely to the other end as well.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151223_162720.jpg" width="200">
			<img src="images/IMG_20151223_163303.jpg" width="200">
			_________________
		</td>
		<td>
			The E3D-v6 cooling fan should be to the same side as the proximity sensor, if you plan to use the cooling fan. 
			Otherwise, it could be turned to the other side as well, but is should be to one of the sides, to allow free airflow.
		</td>
	</tr>
	<tr>
		<td>
			_________________
		</td>
		<td>
			Recalibrate the origin for the bed. The new hot end and mount should have have the same X axis offset as the old one. 
			However, the Y axis offset need to be adjusted, and the Z axis offset probably need adjustment as well.
			<br>
			Turn off the printer, remove the DS card and put it in your PC. 
			<ul>
				<li>Edit the file sys/homey.g on the printers SD card.</li>
				<li> Find the LAST G1 command, it should look like this:<br>
					`G1 Y3 F2000       ; ADJUST the Y value to put the nozzle on the edge of the bed`
				</li>
				<li> Change this line to: <br>
					`G1 Y12 F2000      ; ADJUST the Y value to put the nozzle on the edge of the bed`
				</li>
				<li>Save and exit</li>
				<li>Edit the file sys/homeall.g</li>
				<li>Same as before, change the last `G1 Y3 F2000` to `G1 Y12 F2000`</li>
				<li>Save and exit</li>
			<ul>
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20160105_151142.jpg" width="200">
			_________________
		</td>
		<td>
			Replace the SD card in the printer and turn the printer on
			Use the web interface to home the X axis. The print nozzle should be just over the border of the glass plate on the print bed.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20160105_151016.jpg" width="200">
			_________________
		</td>
		<td>
			Use the web interface to home the Y axis, the nozzle it should be over the glass plate, just a few mm inside of the glass plate on the print bed. 
			If you add 20 cm to the Y position, it should still be over the glass plate. 
		</td>
	</tr>
	<tr>
		<td>
			_________________
		</td>
		<td>
			Adjust the Z origin as described in the section "Setting the Z Probe" in the <a href="https://reprappro.com/documentation/ormerod-2/axis-compensation/#X_Y_and_Z_axis_calibration">Ormerod 2 documentation</a>.
		</td>
	</tr>
	<tr>
		<td>
			_________________
		</td>
		<td>
			Inserting the PTFE tube in the hot end is described  in section "PTFE Tubing (Where Applicable)" in the <a href="http://wiki.e3d-online.com/wiki/E3D-v6_Assembly">E3D-v6 Assembly</a>.
			Inserting the PTFE tube in the extruder is describes in section "The tongue" in the <a href="https://reprappro.com/documentation/ormerod-2/hot-end-assembly/">Ormerod 2 documentation</a>.
		</td>
	</tr>
</table>

### Optionally mount the print cooling fan

<table>
	<tr>
		<td>
			<img src="images/IMG_20151228_102309.jpg" width="200">
			_________________
		</td>
		<td>
			Mount the fan on the fan duct, using the two M3 screws. Make sure the fan blows into the fan duct. 
			(Different fans may mount differently. For mine, the M3 screws digged in to the fan, no nuts needed).
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20151228_113644.jpg" width="200">
			<img src="images/IMG_20151228_113736.jpg" width="200">
			_________________
		</td>
		<td>
			Mount the fan duct, using the M3x20mm screw and M3 nut, and adjust the fan in a way that it does not touch the bed, and points just below the heater block.
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20160104_185222.mark.jpg" width="200">
			_________________
		</td>
		<td>
			The fan should be connected to the pins "FAN +12V" and "FAN GND" on the duet board. 
			In case of the "Hot end assembly – Quick-set" this supply is already in one of the molex connectors at the hot end, see section 
			"Wiring the hot end connector" in the <a href="https://reprappro.com/documentation/ormerod-2/hot-end-assembly-quick-set/">Ormerod 2 documentation</a>.
			If you have the ordinary hot end, you have to look at the Duet board. In one of the corners you will find the FAN0 pins. 
			The connector and excess wire we cut off earlier from the E3D-v6 fan should fit the pins. Make sure red wire is "FAN +12V" and black wire is "FAN GND".
		</td>
	</tr>
	<tr>
		<td>
			<img src="images/IMG_20160104_185323.jpg" width="200">
			<img src="images/IMG_20160104_185426.jpg" width="200">
			_________________
		</td>
		<td>
			You can get the wire out of the Duet enclosure together with one of the cabel looms, but do wrap some heavy tape around the wire where it touches the metal enclosure.
			The wires will probably have to be extended to reach all the way to the fan, 
			make the wires follow the cable loom going to the hot end, and make sure the wire is long enough for any hot end movement.
		</td>
	</tr>
	<tr>
		<td>
			_________________
		</td>
		<td>
			Turn on the printer and open the web interface. 
			Test the cooling fan using the web interface to set the speed to 35% and 100%. 
			(35% is det default minimum when running the fan in Slic3r). If the fan does not start, check for any physical hindrance in the fan duct (try to remove the fan momentarely). 
			Some fans may not start at 35%, but perhaps at 40% instead. Adjust the parameters in your slicing software accordingly.
		</td>
	</tr>
</table>			



