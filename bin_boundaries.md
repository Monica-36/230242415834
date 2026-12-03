
##Original data:5,4,10,20,30,32,35,42,60,65,67,70

##sorted:4,5,10,20,30,32,35,42,60,65,67,70 

Bin 1= 4,5,10,20

Bin 2=30,32,35,42

Bin 3=60,65,67,70

##In Bin 1- MIN=4 MAX =20

5 is closer to 4 

10 is closer to 4

 Smoothed Bin 4,4,4,20
 
##Bin 2-Boundaries 30 min and 42 max 

 32 is closer to 30
 
35 is closer to 30

Smoothed Bin 30,30,30,42

##Bin 3-	Boundaries 60 min and 70 max

65 is equidistant from both boundaries(min and max). By standard lower-bound tie-breaking convention, we assign to 60
 
Smoothed Bin3:60,60,70,70
