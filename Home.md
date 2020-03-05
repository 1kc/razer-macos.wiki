# Driver file explanations

## Ported drivers

Razer common drivers ported from Linux to macOS:

	razercommon.c	        
	razercommon.h	   

Razer keyboard drivers, function signatures modified to work with Razer common:
     
	razerkbd_driver.c	
	razerkbd_driver.h	

## Shared drivers

The following drivers are directly imported from [openrazer](https://github.com/openrazer/openrazer/tree/master/driver). They can be share between Linux and macOS without modification.

Razer Chroma control:

        razerchromacommon.h
	razerchromacommon.c	
	
