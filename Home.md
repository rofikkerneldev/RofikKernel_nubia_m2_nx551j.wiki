### ## Kernel for msm8953 devices

### ## Hy my name Abdur Rofik aKa rsoft3d, i see currently no active development for Nubia M2, i interested to bring my device alive with added some Modification kernel and Share with you.

### ## RofikKernel is Kernel for ZTE Nubia M2 (nx551j) focussed on add more features not available on Stock kernel

### ## kernel is focussed on Android 9 (PIE) and 8 (OREO)  roms

### ## -LineageOS 16
### ## -Ressurection Remix 7.0.2 (Tested by Me)

### ## To Enable/Switch some Addtional Feature of this kernel :
### ## -Your Phone must be Rooted 
### ## - Use Kernel Editor (Like SmartPack Kernel manager (tested by me))
### ## Note : not all kernel editor support read feature this kernel outside list uphead

### ## How to  flash this kernel :
### ## - I recommend you to backup /Boot partition in TWRP, if something goes wrong you can Restore it
### ## - Download zip file
### ## - Install in twp without Wipe data needed

### ## -Reboot

jet806
Message # 7588 05/16/20, 18:58

Local
*****
[offline]

Group:  Friends w3bsit3-dns.com
Posts: 131
Registration: 3/9/13
ZTE Blade A1

Reputation: 9-    +

Rdhms@05.05.20, 12:38 *
path data / system / battery-saver


This is understandable, but I do not have root rights. I thought there might be another way via TWRP


--------------------
Just vduy it!
In FAQ A COMPLAINT
NAME QUOTE 
rdhms
Message # 7589 05/16/20, 19:00

Local
*****
[offline]

Group:  Friends w3bsit3-dns.com
Posts: 390
Registration: 10/29/14

Reputation: 14-    +

* jet806 , there is a console in tvrp, do you know Linux commands? if so, go to the directory and delete, if you don’t read how to do it
In FAQ A COMPLAINT
NAME QUOTE 
rsoft3d
Message # 7590 05/16/20, 11:10 p.m.

Visitor
**
[online]

Group:  Active users
Posts: 17
Joined:
04/12/20 ZTE Nubia M2 NX551J

Warnings:
( 0 %) -----

Reputation: -  5  +

use twrp filemanager
In FAQ A COMPLAINT
NAME QUOTE 
rsoft3d
Message # 7591 05/16/20, 11:39 p.m.

Visitor
**
[online]

Group:  Active users
Posts: 17
Joined:
04/12/20 ZTE Nubia M2 NX551J

Warnings:
( 0 %) -----

Reputation: -  5  +

new RofikKernel Add another Stableplus assembly name, the same as Stock (from los16), but with some minimal features like joystik, Reenabled, etc.
and the experimental version is a kernel with heavy changes like add-hotplug processor , governor, setup, etc.



Download
download Googledrive

changes
[B] StablePlus Version [/ B] 
Version 1.0 
-unlocking some TCP Congestion (Like westwood, veno for better network speed) 
-enable zram comppression in LZ4 for better ram swap 
-Add USB joystik Dragonrise (dualshock joystick are mass produced in China) 
Russian 
-Small changes 
CPU hOTPLUG 
-Add AIO (all in one hotplug) 
alarm 
-introduction various equipment PowerOff anxiety (but does not work, the phone is not reset, because the kernel 3.18.140 removed lockout reset feature) 


[B] Experimental Version [ / B] 
Version 1.1-a 
-minor changes 
CPU HOTPLUG 
-Add AIO (ALL in one hotplug) 
Alarm
-implementation various PowerOff alarm technique (but not work yed, phone donot restart, because in kernel 3.18.140 they deleted reset block function) 


Version 1.1 - 

Major Update 
* OTG 
-disable OTG FSM 

* FS 
-remove Fsync toggle 
-Asynchronous-Fsync 


* ZRAM 
-Enable LZ4 algorithm support 

* CPU Control 
Add msm8953 voltage control 

* CPU GOVERNOR 
-elementalX v2 
-relaxed 
-chill 
-electron 
-zzmoove 
-alucard 
-darkness 
-nightmare 
-yankactive 
-intelliactive 
-clarity 

* HOTPLUG 
-alucard 
-autosmp 
-bricked 
-intelliplug
-mako 
-msmhotplug 
-msmsleeper 
-thunderplug 
-zendecision 

* Display COLOR 
-Add KCAL Color Control (DISABLED) 
-Enable Nubia Stock Color enhanced & prep 

Version 1.0 
--First release 
-enable OTG FSM 
- Add Fsync toggle 
- Add Adreno Idler 
- Add Powersuspend 
-Blu_active CPU Governors 
-FIOPS, MAPLE & ZEN I / O Scheduler 
- Enable TCP Congestion Algorithms: westwood, highspeed, bic, dctcp, hybia, htcp, vegas, veno, scalable, ip, yeah, illinois


Thanks /

### ## Thanks & Credit to :
### ## Allah S.W.T

### ## @highwaystar_ru for LOS 16.0 & Kernel Source
### ## @ztemt for NubiaM2 6.0 Kernel
### ## @otonieru for ASAGAO Kernel
### ## @arter97 for Adreno Idler
### ## @faux123& @savoca  for Powersuspend,Asynchronous-Fsync,kcal color control
### ## @eng.stk for Blu_active Governor
### ## @franciscofranco for Fsync Toggle & mako hotplug
### ## @frap129 io/cpugovernor
### ## Brandon Berhent for zen IO & zen hotplug
### ## Jens Axboe, Shaohua Li for FIOS IO
### ## optimumpr &  virtvoid voltage control
### ## @alucard_24 cpu&hotplug governor
### ## @Joe Maples @Ryan Andri
### ## @Aaron Segaert -elemental x
### ## @Paul Reioux  intelliactive governor
### ##  @ZaneZam,Yank555 and ffolkes
### ## @myflux  
### ## @show-p1984 bricked hotplug
### ## @flar2 msmsleeper
### ## @mrg666 autoSMP
### ## varun.chitre15 - thunderplug

***
### ### 