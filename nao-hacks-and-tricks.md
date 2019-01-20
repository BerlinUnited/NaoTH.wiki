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

## some preliminary information about Naoqi v2.8.4
- place an empty file named robocup.conf into home folder
- after that a domain socket /tmp/robocup exists and can be subscribed to
- communication will be using some kind of binary json messages
- a lib to decode will be provided by softbank robotics europe
- the first frame will contain information about message structure for sending and receiving data
- setting stiffness is said to instant
- same counts for setting led's
- dcm/lola cycle time is 12ms
- messages from lola are encoded with msgpack (see: https://github.com/msgpack)
- first frame contains structure of data plus data
- succeding frames will contain only data
- seems one has to first get data before sending data otherwise nothing may happen
- example of fist decoded frame from lola socket
```
{
    "Header": {
        "Sensors": {
            "Accelerometer": [
                "X",
                "Y",
                "Z"
            ],
            "Angles": [
                "X",
                "Y"
            ],
            "Battery": [
                "Current",
                "Temperature",
                "Status",
                "Charge"
            ],
            "Current": [
                "HeadYaw",
                "HeadPitch",
                "LShoulderPitch",
                "LShoulderRoll",
                "LElbowYaw",
                "LElbowRoll",
                "LWristYaw",
                "LHipYawPitch",
                "LHipRoll",
                "LHipPitch",
                "LKneePitch",
                "LAnklePitch",
                "LAnkleRoll",
                "RHipRoll",
                "RHipPitch",
                "RKneePitch",
                "RAnklePitch",
                "RAnkleRoll",
                "RShoulderPitch",
                "RShoulderRoll",
                "RElbowYaw",
                "RElbowRoll",
                "RWristYaw",
                "LHand",
                "RHand"
            ],
            "FSR": [
                "LFoot/FrontLeft",
                "LFoot/FrontRight",
                "LFoot/RearLeft",
                "LFoot/RearRight",
                "RFoot/FrontLeft",
                "RFoot/FrontRight",
                "RFoot/RearLeft",
                "RFoot/RearRight"
            ],
            "Gyroscope": [
                "X",
                "Y",
                "Z"
            ],
            "Position": [
                "HeadYaw",
                "HeadPitch",
                "LShoulderPitch",
                "LShoulderRoll",
                "LElbowYaw",
                "LElbowRoll",
                "LWristYaw",
                "LHipYawPitch",
                "LHipRoll",
                "LHipPitch",
                "LKneePitch",
                "LAnklePitch",
                "LAnkleRoll",
                "RHipRoll",
                "RHipPitch",
                "RKneePitch",
                "RAnklePitch",
                "RAnkleRoll",
                "RShoulderPitch",
                "RShoulderRoll",
                "RElbowYaw",
                "RElbowRoll",
                "RWristYaw",
                "LHand",
                "RHand"
            ],
            "Sonar": [
                "Sonar/Left",
                "Sonar/Right"
            ],
            "Status": [
                "HeadYaw",
                "HeadPitch",
                "LShoulderPitch",
                "LShoulderRoll",
                "LElbowYaw",
                "LElbowRoll",
                "LWristYaw",
                "LHipYawPitch",
                "LHipRoll",
                "LHipPitch",
                "LKneePitch",
                "LAnklePitch",
                "LAnkleRoll",
                "RHipRoll",
                "RHipPitch",
                "RKneePitch",
                "RAnklePitch",
                "RAnkleRoll",
                "RShoulderPitch",
                "RShoulderRoll",
                "RElbowYaw",
                "RElbowRoll",
                "RWristYaw",
                "LHand",
                "RHand"
            ],
            "Stiffness": [
                "HeadYaw",
                "HeadPitch",
                "LShoulderPitch",
                "LShoulderRoll",
                "LElbowYaw",
                "LElbowRoll",
                "LWristYaw",
                "LHipYawPitch",
                "LHipRoll",
                "LHipPitch",
                "LKneePitch",
                "LAnklePitch",
                "LAnkleRoll",
                "RHipRoll",
                "RHipPitch",
                "RKneePitch",
                "RAnklePitch",
                "RAnkleRoll",
                "RShoulderPitch",
                "RShoulderRoll",
                "RElbowYaw",
                "RElbowRoll",
                "RWristYaw",
                "LHand",
                "RHand"
            ],
            "Temperature": [
                "HeadYaw",
                "HeadPitch",
                "LShoulderPitch",
                "LShoulderRoll",
                "LElbowYaw",
                "LElbowRoll",
                "LWristYaw",
                "LHipYawPitch",
                "LHipRoll",
                "LHipPitch",
                "LKneePitch",
                "LAnklePitch",
                "LAnkleRoll",
                "RHipRoll",
                "RHipPitch",
                "RKneePitch",
                "RAnklePitch",
                "RAnkleRoll",
                "RShoulderPitch",
                "RShoulderRoll",
                "RElbowYaw",
                "RElbowRoll",
                "RWristYaw",
                "LHand",
                "RHand"
            ],
            "Touch": [
                "ChestBoard/Button",
                "Head/Touch/Front",
                "Head/Touch/Middle",
                "Head/Touch/Rear",
                "LFoot/Bumper/Left",
                "LFoot/Bumper/Right",
                "LHand/Touch/Back",
                "LHand/Touch/Left",
                "LHand/Touch/Right",
                "RFoot/Bumper/Left",
                "RFoot/Bumper/Right",
                "RHand/Touch/Back",
                "RHand/Touch/Left",
                "RHand/Touch/Right"
            ]
        },
        "Actuators": {
            "Chest": [
                "Red",
                "Green",
                "Blue"
            ],
            "LEar": [
                "0",
                "36",
                "72",
                "108",
                "144",
                "180",
                "216",
                "252",
                "288",
                "324"
            ],
            "LEye": [
                "Red/45",
                "Red/0",
                "Red/315",
                "Red/270",
                "Red/225",
                "Red/180",
                "Red/135",
                "Red/90",
                "Green/45",
                "Green/0",
                "Green/315",
                "Green/270",
                "Green/225",
                "Green/180",
                "Green/135",
                "Green/90",
                "Blue/45",
                "Blue/0",
                "Blue/315",
                "Blue/270",
                "Blue/225",
                "Blue/180",
                "Blue/135",
                "Blue/90"
            ],
            "LFoot": [
                "Red",
                "Green",
                "Blue"
            ],
            "Position": [
                "HeadYaw",
                "HeadPitch",
                "LShoulderPitch",
                "LShoulderRoll",
                "LElbowYaw",
                "LElbowRoll",
                "LWristYaw",
                "LHipYawPitch",
                "LHipRoll",
                "LHipPitch",
                "LKneePitch",
                "LAnklePitch",
                "LAnkleRoll",
                "RHipRoll",
                "RHipPitch",
                "RKneePitch",
                "RAnklePitch",
                "RAnkleRoll",
                "RShoulderPitch",
                "RShoulderRoll",
                "RElbowYaw",
                "RElbowRoll",
                "RWristYaw",
                "LHand",
                "RHand"
            ],
            "REar": [
                "324",
                "288",
                "252",
                "216",
                "180",
                "144",
                "108",
                "72",
                "36",
                "0"
            ],
            "REye": [
                "Red/0",
                "Red/45",
                "Red/90",
                "Red/135",
                "Red/180",
                "Red/225",
                "Red/270",
                "Red/315",
                "Green/0",
                "Green/45",
                "Green/90",
                "Green/135",
                "Green/180",
                "Green/225",
                "Green/270",
                "Green/315",
                "Blue/0",
                "Blue/45",
                "Blue/90",
                "Blue/135",
                "Blue/180",
                "Blue/225",
                "Blue/270",
                "Blue/315"
            ],
            "RFoot": [
                "Red",
                "Green",
                "Blue"
            ],
            "Skull": [
                "Front/Left/1",
                "Front/Left/0",
                "Middle/Left/0",
                "Rear/Left/0",
                "Rear/Left/1",
                "Rear/Left/2",
                "Rear/Right/2",
                "Rear/Right/1",
                "Rear/Right/0",
                "Middle/Right/0",
                "Front/Right/0",
                "Front/Right/1"
            ],
            "Sonar": [
                "Sonar/Left",
                "Sonar/Right"
            ],
            "Stiffness": [
                "HeadYaw",
                "HeadPitch",
                "LShoulderPitch",
                "LShoulderRoll",
                "LElbowYaw",
                "LElbowRoll",
                "LWristYaw",
                "LHipYawPitch",
                "LHipRoll",
                "LHipPitch",
                "LKneePitch",
                "LAnklePitch",
                "LAnkleRoll",
                "RHipRoll",
                "RHipPitch",
                "RKneePitch",
                "RAnklePitch",
                "RAnkleRoll",
                "RShoulderPitch",
                "RShoulderRoll",
                "RElbowYaw",
                "RElbowRoll",
                "RWristYaw",
                "LHand",
                "RHand"
            ]
        },
        "RobotConfig": {
            "Body/BodyId": "P0000073A03S83I00015",
            "Body/Version": "6.0.0",
            "Head/FullHeadId": "P0000074A03S84A00011",
            "Head/Version": "6.0.0"
        }
    },
    "Accelerometer": [
        -0.402363,
        0.134121,
        -10.3752
    ],
    "Angles": [
        -0.0278032,
        -0.0805342
    ],
    "Battery": [
        0.002,
        2.7,
        -32552,
        1
    ],
    "Current": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    "FSR": [
        0.0912072,
        0.174319,
        0.00124761,
        0.00362344,
        0.387339,
        0.116327,
        0,
        0.000932143
    ],
    "Gyroscope": [
        -0.00186421,
        0.000266316,
        -0.00186421
    ],
    "Position": [
        0.11194,
        -0.19486,
        2.02944,
        -0.0337899,
        -1.3653,
        -0.194776,
        -0.83914,
        -1.05688,
        0.77778,
        -1.55543,
        1.55697,
        0.753152,
        -0.283748,
        -0.00609398,
        -1.48342,
        1.53711,
        0.75477,
        -0.248466,
        0.733294,
        0.3267,
        0.811444,
        0.0307219,
        0.51845,
        0.0944,
        0.0432
    ],
    "Sonar": [
        0,
        0
    ],
    "Stiffness": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    "Temperature": [
        38,
        38,
        38,
        38,
        38,
        38,
        38,
        33,
        27,
        27,
        27,
        27,
        27,
        27,
        27,
        27,
        27,
        27,
        38,
        38,
        38,
        38,
        38,
        38,
        38
    ],
    "Touch": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    "Status": [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ]
}
```

## Properties

- 3840 MB Memory available
- Intel(R) Atom(TM) CPU  E3845  @ 1.91GHz (family: 0x6, model: 0x37, stepping: 0x9) (4 real cores)


## Nao V6 Stuff
Wir haben die folgende Nachricht von den Hulks über die Dortmunder bekommen:

Hi Heinrich, das ist die Nachricht die wir von den Hulks über die Dortmunder bekommen haben:

Moin,

zuallererst hier ist das besagte Repository: https://gitlab.com/clemolgat-SBR/leopard-imaging

Was ich bisher zu den Kameras weiß:

- Die obere ist über USB3, die untere Kamera über USB2 angeschlossen
- Die Kameras sind ja MIPI Devices, das MIPI wird von zwei Cypress CX3 (ARM based) Mikroprozessoren in USB3 umgewandelt
- Die Firmware der CX3 wird/wurde scheinbar von Softbanks selbst entwickelt und übernimmt dabei die Übersetzung von USB HiD Kamera befehlen (und extensions) in OV5640 Befehle
- Das SDK für die CX3 Mikroprozessoren lässt sich scheinbar nach einer Registrierung bei Cypress kostenlos runterladen (nicht ausprobiert)
- Die (binary) Firmware ist auf den Robotern in /usr/share/firmware/CX3RDK_OV5640_USB<X>.img zu finden
- Diese wird wohl automatisch nach einem Neustart auf die Roboter geflashed
- Es werden sechs extensions in den Tests erwähnt: VERSION, AVERAGE_LUMINANCE, TEST_PATTERN, HORIZONTAL_FLIP, VERTICAL_FLIP, read/write ExposureMetering schreiben/lesen von Registeradressen auf der Kamera
Siehe dazu: https://gitlab.com/clemolgat-SBR/leopard-imaging/blob/master/test-firmware/libCamera/include/CameraLIOV5640.hpp
Und: https://gitlab.com/clemolgat-SBR/leopard-imaging/blob/master/test-firmware/libCamera/src/CameraLIOV5640.cpp#L74


Das ist glaube ich erstmal alles, was ich dazu bisher an wissen ansammeln konnte. Ich hoffe, dass es euch weiterhilft.

------------------------------------------------------

Das Repo habe ich komplett in unsere Gitlab gecloned: https://gitlab.informatik.hu-berlin.de/berlinunited/tools/leopard_image_copy