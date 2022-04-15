### SegmentCount
Total num of segments.
***
### FirstSegmentAngleOffset
Angle offset of the first segment in degrees.
***
### Clockwise
Direction of [_Select_](#Selection)/[_Press_](#Press).
***
### OuterRadius
"Limit" of the selector ring (pointless?..).
***
### RingThickness
How thick is ring.
***
### SplitThickness
How much free space leave between segments.
***
## Arc
"Steal" segment from ring.
***
### ArcType
Duh>? Better just to leave it as is.
***
### ArcAngle
"Stolen" segment of ring in degrees.
***
### ArcBySegment
That one dumb friend people always talking about. Basically [_ArcAngle_](#ArcAngle) but instead of degrees takes number of initial segments to "steal" (note that segment count won't be affected). 
***
### UbalanceManual
Manually adjust "mid-height" of [_Arc_](#Arc).
***
### UseAutobalance
Automatically adjust "mid-height" of [_Arc_](#Arc) to be at center.
***
## Border and Border setup

### BorderColor
Border fill color. Alpha controls alpha affect.
***
### BorderType
Soft/hard corners of border.
*** 
### SeparateBordersBy##
Do we split settings between ## or not.
***
### ##BorderSoftness
Soft falloff of ## border.
***
### ##BorderHardEdge
End of ## border.
***
### ##BorderThickness
Start of ## border.
***
## Press
Press and it's behavior. Has higher priority over [_Selection_](#Selection).
***
### PressType
Select only [_Pressed_](#Pressed) segment or every one up to including itself.
***
### Pressed
Press-marked segment.
***
## Selection
Selection and it's behavior. Has lower priority over [_Press_](#Press).
### 
Select only [_Selected_](#Selected) segment or every one up to including itself.
***
### Selected
Select-marked segment.