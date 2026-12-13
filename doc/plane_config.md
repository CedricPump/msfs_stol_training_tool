# Add new plane to STOL Training Tool

## Plane Identity Matching

All plane models and variation are matched throug three available SimVariables: "ATC TYPE", "ATC MODEL" and "TITLE"
A plane model cant be clearly identified by one of them. Most developers give uniques models. Others use the same for trikes and taildraggers and you need to look for some keyword in the title.
Therefore the tool performs a regular expression match on all the of these valuse combined in the PlaneConfig.Identity.

`Ident = Type|Model|Title`

the Plane Config contains a regex that needs to match that Ident for the plane while being distinct from other planes.
also it needs a unique key to select it from the list of configs. It can be anything as long as it's unique but Type|Model is best practice for now.

e.g.:

```json
    {
        "Class": "Unlimited",
        "CollisionNoseIndex": 5,
        "CollisionPropIndex": 8,
        "CollisionWheelLeftIndex": 1,
        "CollisionWheelNoseTailIndex": 0,
        "CollisionWheelRightIndex": 2,
        "CollisionWheelWingtipLIndex": 3,
        "CollisionWheelWingtipRIndex": 4,
        "PropStrikeThreshold": 26,
        "DisplayName": "Kitfox",
        "GearOffset": -0.45,
        "IsTaildragger": true,
        "Key": "Kitfox|Fox2",
        "Regex": "^Kitfox\\|Fox2(?:\\|.*)?$",
        "MaxGForce": 3.0,
        "MaxVSpeed": -700
    },
```

### How to figure it out?

Option: Throug the Tool

1. Open Tool
2. check debug
3. click auto select
4. click apply.

it will ouput the requred data in the log field:
```text
Plane set: J3 Cab config found
[DEBUG]: Using:
Type: "Single Engine Prop"
Model: "J3-65C"
Title: "Piper Cub J-3 Clean/New"
Config: True ("J3 Cab")
```

These need to be passed to Steffie Tool developer or converted into Regex directly.

Option: Through Simvar Watcher

1. Start Simvar Watcher
2. Connect
3. Read: "ATC TYPE", "ATC MODEL" and "TITLE"

## GearOffset

In MSFS a planes Position is reported by its center of mass. That position is now equal to the main gear position relevant for the line alingment. 
For that reason we need a variable called Gear Offset that tunes the measurement for all planes. The default matches a lot of taildraggers but not all.
To test the wheel Offset use the Teleport button at any STOL field. It should align the wheels of a plane with the lines edge. If that alingmentis set off the GearOffset needs to be tweaked.
Aligment: on Teleport the plane is teleported for a score of 0 feet. that meas the deflated part of the Wheel (in MSFS more clipping than deflation) is just off the line. 
Any intersection of the wheel and the line would be a -1 score (a scratch). The alinment is not the center of the line and not the center of the axis.


## Collision Wheel Index

The tool finds out if a plane is touched down by checking the wheels collision with ground. This is needes cause any othe part such as Tailwheesls or wingtips would trigger a touchdown event as well.
There is a best practice of how wheels should be matched to Collision Indices but not every developer follows those. 
If wheel indicotors do not show correctly in the tool for divverent plane orentations these indices need to be adopted.

### How to figure it out?

1. Start Simvar Watcher
2. read Values for "CONTACT POINT IS ON GROUND:0" for 0 to 20
3. put plane into orentation: 3 Point on ground, nosed over/tail raises or Nosewheel raised, tingtouch one main wheel up.
4. read wheel index from where the index becomes 1

## Collision Wingtip Index

Same as Wheel index but for wing strikes.

## Prop strike threshold

it is a value used to calculate a prop strike when the plane has no prop colision event.
can be left at default and fine tuned later

### How to figure it out?

1. Start Simvar Watcher
1. Pause the sim
2. rotate the plane until propstrike using "PLANE PITCH DEGREES" in [degree] (write Value, Try set value)
3. Unpause shortly to give plane time to reallign hight through gear collision
4. repeat until prop strike angle is found