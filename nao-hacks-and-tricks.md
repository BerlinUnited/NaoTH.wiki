## Factory Calibration of the Joints

The results of the automatic joint calibration are stored in the **internal memory** of the robot:  
`/media/internal/`

**NOTE** DO **NOT** DELETE DeviceHeadInternalGeode.xml  

Files like Device_Body_dump_sav_P0000073A03S83I00011.xml_2018-11-30T225842.570Z can be savely deleted


The calibration values for the joint are in:   
`/media/internal/log`
This files are **NOT** deleted after a factory reset. Deleting those files triggers a recalibration procedure.  
**NOTE**: the weird "wake up choreography" of the robot seems to be the calibration procedure for the joints and sensors.

Some more or less usefull tools are to be found at /opt/aldebaran/bin

## Nao V6 Stuff
[Nao V6](Nao-V6)



