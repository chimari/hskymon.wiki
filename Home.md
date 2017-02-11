# hskymon - Sky Monitor for SUBARU Telescope

__hskymon__ is a telescope monitoring software for
SUBARU Telescope. It can be useful for actual observation and
also for obs preparation as a telescope simulator.  
It is developed on a linux (ubuntu) system with Gtk+2.8 or later (and
xmlrpc-c if you connect to the Gen2 status server).  
You can use it on your PCs -- any UNIX, Microsoft Windows (binary with installer is available), and maybe MacOSX.

#  Download
*  You can downlod the latest version via github.  
    ```
    % git clone https://github.com/chimari/hskymon.git
    ```
*  source code (common for UNIX/Windows) -- [ver-2.8.10-20170201](http://hds.skr.jp/hskymon/hskymon-2.8.10-20170201.tar.gz)
*  Windws 32bit ver. (maybe OK also in 64bit OS. WinXP or later / This version cannot connect  to the Gen2 status server.) with installer -- [ver2.8.10](http://hds.skr.jp/hskymon/hskymon-2.8.10-win32-installer-en.EXE)
*  Windws 64bit ver. (If you've installed the 32bit ver. hskymon, please uninstall it  prior to the installation. / This version cannot connect  to the Gen2 status server.) with installer -- [ver2.8.10](http://hds.skr.jp/hskymon/hskymon-2.8.10-win64-installer-en.EXE)
*  [Change Log](http://hds.skr.jp/hskymon/ChangeLog)

#  How to install
###  Compile from source (linux / MacOSX with Xquartz) [#j39f85c1]
1.  extract the source tar ball and change directory.
1.  If you download the source code via git  
    ```
    % git clone https://github.com/chimari/hskymon.git
    ```  
    Then,  
    ```
    % cd hskymon  
    ```  
    ```
    % touch configure configure.ac aclocal.m4 Makefile.am Makefile.in
    ```  
    This is necessary to avoid errors on aclocal.
1.   __./configure__  
or __./configure --with-xmlrpc__ (XMLRPC option to connect with the Gen2 status server)  
    If you compile with the XMLRPC option, you need libxmlrpc-c-devel (or something like that in your distribution) package.  
    If you find some errors concerning aclocal etc. stop the configure script, please use ./autogen.sh instead of ./configure .
1.  __make__
1.  __sudo make install__

###  Installation on Windows
*  Just download and execute the installer (.EXE)
*  Windows ver. of hskymon does not have XMLRPC option.

###  Compile on Windows with msys1.x (32bit; just a memo for developer)
*  You can compile this program on the Windows system with msys + mingw + gtk for Win32.
*  Extract the source tar-ball in your msys environment.
Then, run __makewin32.sh__ to create hskymon.exe in ~/dist/bin/ .

###  Making an environment with msys2 (just a memo for developer)
*  Download of msys2 from
[here](http://sourceforge.net/projects/msys2/files/Base/). You should use 64bit ver., if your system is 64bit OS
(64Bit=x86_64, 32Bit=i686).
*  Update msys2  
    ```
    $ pacman -Suy
    ```
*  Installation of some programs  
    ```
    $ pacman -S vim gcc git gcc-libs openssh make
    ```  
    ```
    $ pacman -S mingw-w64-x86_64-toolchain
    ```  
    ```
    $ pacman -S mingw-w64-x86_64-libxml2
    ```  
    ```
    $ pacman -S mingw-w64-x86_64-gtk2
    ```  
    ```
    $ pacman -S automake autoconf libtool openssl
    ```  
    You can search packages with  
    ```
    $ pacman -Ss (a part of package name) 
    ```
*  Clone the source code via git  
    ```
    % git clone https://github.com/chimari/hskymon.git
    ```
*  touch  
    ```
    % cd hskymon
    ```  
    ```
    % touch configure configure.ac aclocal.m4 Makefile.am Makefile.in
    ```
*  Edit makewin32.sh and execute  
    ```
    remove '-m pentium3'
    ```  
    ```
    CFLAGS=-O3 --> -O2。
    ```

#  File types for object list
You can use the following types for your target list.
###  OPE file
You can use __OPE__ files for Subaru SOSs/Gen2.
*  If OPE load some PRM file, in which stores standard stars, they are also automatically loaded. Or you can merge any PRM files manually ([[Menu>#a85b7c5b]] in Main Window-->"File"-->"Merge PRM").
*  If you are using hskymon with XMLRPC option on Gen2 system, you can synchronizedly open OPE files opened in IntegGUI ([[Menu>#a85b7c5b]] in Main window-->"File"-->"Sync OPE with IntegGUI".

###  CSV (camma separated) list
You can also use __CSV list__ text files for your target list like  
    ```
    Object Name, RA(hhmmss.ss), Dec(ddmmss.ss), Equinox, Free comments
    ```  
    . For example,  
    ```
	HD94028     ,105128.1 ,+201639.0 ,2000,  <comments>
    ```  
    ```
	BD+36 2165  ,111248.0 ,+354343.9 ,2000,  Mv=8.4  Fe/H=-2
    ```  
    ```
	HD97916     ,111554.2 ,+020512.1 ,2000,  Mv=10.2 Fe/H=-2
    ```  
    ```
	BD+51 1696  ,114635.2 ,+505254.7 ,2000   
    ```  
    ```
	BD-13 3442  ,114650.7 ,-140643.5 ,2000,
    ```  
    ```
          ....................................
    ```  
    Load CSV list files : [[Menu>#a85b7c5b]] in Main window-->"File"-->"Open(Merge) CSV List".


#  FAQ
###  How to read OPE files.
In Gen2 system Gen2 : [[Menu>#a85b7c5b]] in Main Window-->__File__-->__Sync OPE w/IntegGUI__ to synchronize OPE files opened in IntegGUI.  
Other environment : [[Menu>#a85b7c5b]] in Main Window-->__File__-->__Open OPE__ or __Merge OPE__ for additional OPE files.

###  It's annoying to load all OPE files in which only one object is contained (COMICS case?).
In this case, you can prepare a CSV text for your target list and put it into the same directory where OPE files are stored.

###  I want to check positions of objects at a specific time and date.
You can change the mode in [[Main Window>#rda4dff8]] from __Current__ to __Set__ mode.  
Then, specify __Date__ and __HST__ to be presented, and click the most left button in __Action__ (__Set Date & Time__) to display the celestial condition at the specific time and date.
*  In this Set mode, you can use __Rew__/__FF__ buttons in __Action__ to show the backward/forward animation. The animation stop with the same button.
*  __Evening__/__Morning__ buttons set the time to the evening/morning on the specific date.

###  Connection to the AllSky Camera (default: CFHT ASIVA Mid-IR)
Push __All Sky Camera__ in __ASC/TelStat__ of [[Main Window>#rda4dff8]].  
*  The default update interval is 120 seconds.
- The differential image between the latest two images is displayed to enhance the contrast of clouds in default.  
If you want to see raw images of AllSky Camera, please check off "AllSky-Cam"-->"Show Diff. Image" in the [[menu>#a85b7c5b]].
*  __SkyCheck__ mode enables you to show the animation using the latest 20 frames of AllSky camera to check the recent sky condition.
*  For quick sky check, you can hide all characters and objects in Sky Monitor with __Hide Objects and Characters__ button in __ASC/TelStat__.

###  Connection to the telescope status server (only w/XMLRPC option)
Push __Telescope Status__ button (Subaru logo at the most right side) in __ASC/TelStat__.
*  It can be stopped by network troubles or reset of Gen2 side. In such case, an error message will appear on the top-right corner of the Sky Monitor.
Push again __Telescope Status__ button to recover.

###  How to show the object list
Choose __List__-->__Object List__ in the [[menu>#a85b7c5b]] of Main Window to pop up Object List Window.

###  How to display the Elevation/Azimuth/Atmospheric Dispersion plot
Select an object in [[Main Target TAB>#x3c77041]] in Object List Window, then push __Plot__ button at the bottom.
*  In [[Plot Window>#p7125302]], you can change the display range of X-axis with mouse wheel scroll.
*  You can select the center of X-axis among MidNight/Current/Meridian.


###  How to show the finding chart of your target
Select an object in [[Main Target TAB>#x3c77041]] in Object List Window, then push __Finding Chart__ button at the bottom.
*  The finding chart image will be retrieved from the other sites (SkyView, SDSS etc.) via HTTP connection.
In some cases,  network connection makes rhis function slow/heavy. 
Please wait, retry, or try other source in such case. If there are no data at the specific sky area (e.g., SDSS), a simple black screen would appear. 
*  You can change the source, size, display scale of the finding chart image in __Image Source__ frame of [[Finding Chart Window>#j68a3fb1]].
Please push __Download & Redraw__ button after changed parameters in this frame to retrieve the new image reflected your parameter changes.
*  You can select an instrument for FOV of the chart in __Instrument__ frame.
The position angle and flip of the image can be also specified.
After changed parameters in this frame, please push __Redraw__ button to reflect your change. 
If you connected to the Gen2 status server, the current instrument on Gen2 system will be automatically selected.

###  I'd like to check my object in SIMBAD or other database.
Please select a object in [[Main Target TAB>#x3c77041]] of Object List Window, then use __Browse__ command at the bottom of the window.
The query result 2 arcmin around the target will be appeared in the browser.

###  The positions of stars, moon, and sun are correct? They look to be shifted a little bit in Sky Monitor.
The fish-eye camera usually makes an image non-linear along the zenith angle.
That's why such shits (along elevation direction mainly) happened among them.
The positions of all objects are updated every minute considering their precession. Its precision is within a few seconds.

#  All functions in hskymon (ver2.8.10)
##  Main Window [#rda4dff8]

![Main](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Main.png)
###  Menu [#a85b7c5b]
![Main_Menu](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Main_Menu.png)  
*  __File__
-- __Sync OPE w/IntegGUI__ : Synchronize OPE files which opened in IntegGUI (only w/XMLRPC option)  
&color(red){Up to 32 OPE files; Max of object numbers in total is 2000.};
    *  __Open OPE__ : Open an OPE files in local system.
    *  __Merge OPE__ : Merge an OPE file in local system.
    *  __Reload OPE__ : Reload OPE files already opened.
    *  __Merge PRM__ : Merge PRM files manually.
    *  __Open CSV List__ : Open CSV text list in local system.
    *  __Merge CSV List__ : Merge CSV text list in local system.
    *  __Quit__ : Quit the program.

*  __List__
    *  __Object List__ : Open Object List Window.

*  __Update__
    *  __AzEl__ : Recalculate and redraw positions of all objects (This is not necessary in usual operation, because they are updated every minute).

*  __AllSky-Cam__
    *  __Show Diff. Image__ : ON/OFF of differential image for AllSky Camera.
-- __Diff. Parameters__ : Change parameters for creating differential images (contrast, base, averaging filters etc.).  After changed parameters, new differential images will be created automatically.  
![DiffImage](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_DiffImage.png)  
        *  __Contrast__ : Contrast for differential images (Larger number create higher contrast).
        *  __Base__ : Zero point for differential images (Larger number create brighter image).
        *  __Filtering__ : Averaging filters for noise reduction.
    *  __Diaplay Parameters__ : Change display parameters for AllSky Camera (To make a good contrast with objects on the skymonitor, AllSky Camera images can be darken.).  
![DispAllSky](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_DispAllSky.png)
        *  __Screen__ : Parameters to change the brightness of AllSky Camera images.
        *  __Saturation Factor__ : Larger number makes higher contrasted images.

*  __Search Param.__
    *  __Standard__ : Change parameters for standard star search.  
    ![Std_conf](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Std_conf.png)  
    Change search parameters for __Standard__ command button in [[Main Target TAB>#x3c77041]] of Object List Window     (Standard Locator/Rapid Rotator/Mid-IR Standard)
        *  __Sky Area__ : delta RA and delta Dec. from the target.
    *  __Database Query__ : Change search parameters for database query in [[Finding Chart Window>#j68a3fb1]].

*  __Info__
    *  __About__ : About this program.
    *  __Help__ : Help for Main Window.
-- __Properties__ : Open [[Properties Window>#ye50eee5]] to change the configuration of the program.  
Changes will be saved in ~/.hskymon and will be also reflected form the next start up.

###  Commands [#k285e415]
![Main_Com](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Main_Com.png)
*  __Mode__
    *  __Current__ : Display objects in current time.
    *  __Set__ : Display objects in specified time.
    *  __SkyCheck__ : Display an animation of latest 20 All Sky Camera images to check the sky condition.

*  __Date__ : Date for Set mode.

*  __HST__ : Local time for Set mode (Area name changes with observatory configuration.)

*  __ASC/TelStat__
    *  __All Sky Camera__ : Start to access to All Sky Camera (every 2 minutes in default).
    *  __Hide Objects unused in OPE file__ : Hide objects not used in GetObject in OPE files.
    *  __Hide Objects and Characters__ : Hide all objects and character in the skymonitor for quick check of the sky condition.
    *  __Telescope Status__ : Start to connect to the Gen2 status server to get the telescope status (every 3 seconds; only w/XMLRPC option).

*  __Action__
-- __Set Date & Time__ : In Set mode : Calculate and draw positions in specified time.  
In Current mode : Set the current date and time into __Date__ and __HST__ GUI.
    *  __Evening__ : (Set mode) Set the time to evening (sunset +24 min) of the specified date.
    *  __Rew__ : (Set mode) Start reverse animation.
-- __FF__ : (Set mode) Start animation.  
Click again to stop the animation.
    *  __Mornning__ : (Set mode) Set the time to morning (sunrise -24 min) of the specified date.
- __Sz.__ : Change the font size of object names.  


##  Object List Window [#k971505e]
###  Main Target TAB [#x3c77041]
![List](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_List.png)  
&color(red){The table in this TAB synchronize by clicking an object in [[Main Window>#rda4dff8]].};  
The parameters shown in the table can be configured in [[Properties Window>#ye50eee5]].
1.  Check mark : Only checked objects appear in Sky Monitor.
+ Lock mark : (Only w/XMLRPC option) The Subaru logo will appear here for the obeject at which telescope might be watching.  
The locked object is selected when the distance between the object's coordinate and the current telescope position is less than 1 degree and the smallest among the object list.  
Of course, the telescope offset and dithering offset is not counting here. This means that this lock mark is not perfect in all time.
1.  Object Number : (OPE file number)-(Object number in OPE file). (Sortable)
1.  __Def.__ : Definition in OPE file (Sortable)。&color(red){Not displayed in default setting. Please change the configuration [[here>#mb9a6e12]].};
1.  __Name__ : Object names. Colored in each OPE file (Sortable)
1.  __Az__ : Azimuth [deg] (Sortable)
Az display ramge can be changed in __AzEl__ at the bottom of this TAB (default: -180 to +180).
1.  __El__ : Elevation [deg] (Sortable)
1.  Up/Down mark : Current status of the object mortion.
    *  &color(blue){Blue}; : El > 60
    *  &color(green){Green}; : 30 < El < 60
    *  &color(orange){Yellow}; : 15 < El < 30 (out of ADC range)
    *  &color(red){Red}; : 0 < El < 15 (out of Telescope range) 
    *  not displayed : El < 0
1.  __Max. El__ : Max Elevation [deg] and telescope direction at meridian (N or S) (Sortable). &color(red){Not displayed in default setting. Please change the configuration [[here>#mb9a6e12]].};
1.  __Sec Z__ : Airmass (sec(z)). &color(red){Not displayed in default setting. Please change the configuration [[here>#mb9a6e12]].};
1.  __HA__ : Hour Angle [hour] (Sortable)
1.  __Slew__ : (Only w/XMLRPC option) Slewing time from the current telescope position [min&sec] (Sortable)
+ __AD__ : Atmospheric Dispersion [arcsec]  
The distabce between the observing and the guiding wavelengths. Each wavelength can be changed in [[Properties>#ndcbb0e7]] (default: 3500 and 6500).
1.  __Ang__ : Prallactic Angles [deg] (N=0deg, E=90deg)
1.  __H-PA__ : Position angle in HDS w/o ImR [deg] &color(red){Not displayed in default setting. Please change the configuration [[here>#mb9a6e12]].};
1.  __Moon__ : Separation from the moon [deg]. &color(red){Not displayed in default setting. Please change the configuration [[here>#mb9a6e12]].};
1.  __RA__ : Right Accession [hhmmss.ss] (Sortable)
1.  __Dec__ : Declination [+ddmmss.ss] (Sortable)
1.  __Epoch__ : Equinox [year]
1.  __Note__ : Free comments (only for CSV list)

###  Coomand buttons in Main Target TAB [#a72af6ae]
![List_Com](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_List_Com.png)  
These should be used after selected a target in the table.  

*  __Plot__ : Display [[Plot Window>#p7125302]] (Elevation etc.).
*  __AD__ : Display [[Atmospheric Dispersion Chart>#h0da25cb]].
*  __Finding Chart__ : Display [[Finding Chart Window>#j68a3fb1]].
*  __Add__ : Add an object into the list. Its coordinate can be queried in SIMBAD or NED.
    ![AddObj](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_AddObj.png)
*  __Del__ : Delete the object from the table.
*  __Up__ : Move the object upper side.
*  __Down__ : Move the object down side.

*  __AzEl__ : Change the Azimuth display range. Select one of the following, then push reload button.
    *  -270 : -270 < Az < +90
    *  Normal : -180 < Az < +180
    *  +270 : -90 < Az <+270
*  Reload button : Update positions of objects (not necessary in usual operation, because the program automatically calculate them every minute).

*  __Browse__ : Open web browser to access to the web data base sites. Select one of the following, the clock __Go__.
    *  SIMBAD 
    *  NED
    *  SDSS (Data Release 8)
    *  MAST (Mikulski Archive for Space Telescopes) : Observation database mainly for HST
    *  MAST Portal : Interactive site of MAST
    *  IRSA : NASA/IPAC Infrared Science Archive : Observation database mainly for Infrared
    *  Spitzer Archive
    *  CASIS (Cornel Atlas of Spitzer/IRS Sources) : Spitzer/IRS quick reduced spectra 

*  __Standard__ : Search standard for the object selected in [[Main Target TAB>#x3c77041]]. Select one of the following database and click __Search__. The result will be displayed in  [[Standard TAB>#z3d1dac7]].
    *  Standard Locator : Query stars with specified magnitudes and spectral types in __UKIRT Faint Standards__,  __HIPPARCOS__, or __SAO__ catalogs.
    *  Rapid Rotator : Query rapid rotators with specified magnitudes and spectral types.
-- Mid-IR Standard : Query stars with specified IRAS fluxes.  
&color(red){Above 3 connect to SIMBAD to query the database.};((a temporary file, /tmp/database_fc.xml , will be created.))  
The followings are the program own database.
    *  ESO Opt/UV Standard : Display stars in [[ESO Optical and UV spectrophotometric standard:https://www.eso.org/sci/observing/tools/standards/spectra.html]].
    *  IRAF 1D-std (spec16/50) : Display IRAF onedspec standards (spec16 and spec50).
    *  HST CALSPEC : Display stars in [[HST CALSPEC:http://www.stsci.edu/hst/observatory/crds/calspec.html]].
    *  HDS Efficiency : Display spectrophotometric standards for Subaru HDS efficiency measurement.

###  Standard TAB [#z3d1dac7]
![List_Std](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_List_Std.png)  
The result of __Standard Search__ in [[Main Target TAB>#x3c77041]] will be shown here (&color(red){Max 100 stars};).  
The resultant standards are displayed in [[Main Window>#rda4dff8]]  
![Stdanime](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Stdanime.gif)  
with pink circles (red ones are the selected standard in this TAB). The table may be sorted by Dist.(distance from the target [deg]).
*  __Find Standard__ : Re-query standards.
*  __Display Standards in SkyMon__ : ON/OFF of the display of standards in [[Main Window>#rda4dff8]].
*  __Browse__ : Browse the selected standard in SIMBAD using a web browser.
*  __OPE Def.__ : Create a definition for OPE file, Copy to clipboard with the button  on the right side to edit OPE files in a text editor.

###  Finding Chart TAB [#e4c7cbd5]
![List_FC](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_List_FC.png)
Display the objects list queried in [[Finding Chart Window>#j68a3fb1]] (&color(red){Max. 500 objects};).  
Functions of each button in this TAB is almost same as ones in [[Standard TAB>#z3d1dac7]].

##  Plot Window [#p7125302]
![Plot](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Plot.png)
###  Commands [#e7eff1e3]
![Plot_Com](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Plot_Com.png)
*  __Parameter__ : Parameter to be plotted in Y-axis.
    *  __Elevation__ : Elevation
    *  __Azimuth__ : Azimuth (-180 -- +180 deg)
    *  __Atmospheric Dispersion__ : Atmospheric dispersion and Parallactic angle.
    *  __AD-PA vs El.__ : Parallactic angle and Elevation.
    *  __Separation from the Moon__ : Separation from the moon and Elevation.
    *  __HDS PA w/o ImR__ : NsOpt HDS position angle w/o Image Rotator (ImR)
*  __Action__
    *  __Refresh__ : Redraw the plot (Automatic redraw in Current mode every minute)
    *  __Quit__ : Close this window.
    *  __Save as PDF__ : Save the plot to PDF.
    *  __Print Out__ : Print out the plot.
-- __Plot Moon__ : Display the moon elevation plot.  
&color(red){Because the calculation of the moon position require some extent of CPU time, the refresh of the plot might go slow.};。
*  __Plot__
    *  __Single Object__ : Plot only one object selected in [[Main Target TAB>#x3c77041]].
    *  __Selected Objects__ : Plot objects checked in [[Main Target TAB>#x3c77041]].
    *  __All Objects__ : Plot all objects.
*  __Centered on__ : Center of X-axis.
    *  __MidNight__ : Midnight (0h).
    *  __Current__ : Current time (fixed to 1/4 from the left.)
    *  __Meridian__ : Object's meridian time.

###  Mouse wheel scroll [#ucbcee7c]
The X display range can be changed with the mouse scroll wheel.

##  Finding Chart Window [#j68a3fb1]
![FCanime](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_FCanime.gif)
###  Commands [#fe705b13]
*  __Image Source__ : &color(red){After changed parameters in this frame, please click __Download & Redraw__ to retrieve the new finding chart image.};  
    ![FC_source](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_FC_Source.png)  
    *  __Download & Redraw__ : Download and redraw the finding chart image via HTTP.
    *  __Image Source__ : The HTTP source for finding chart images.  
NASA SkyView, SDSS, ESO, StSci etc. are available for the source. ((Temporary files -- /tmp/dss.html, /tmp/dss.jpg etc. -- will be created.))。
    *  __Size__ : Size of the finding chart.[arcmin]  
Only square image can be retrieved. After changed Instrument, the size will be automatically adjusted.
    *  __Scale/Color__ : Only with SkyView, you can choose the display scale (Linear/Log/Sqrt/HistEq/LogLog) and the inverse (__Inv__) of the finding chart image.

*  __Instrument__ : Select the Subaru instrument to be drawn its FOV. &color(red){After changed parameters in this frame, please click __Redraw__ to redraw the FOV of the instrument.};  
![FC_Instrument](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_FC_Instrument.png)
    *  __Redraw__ : Redraw the FOV of the instrument.
    *  __Instrument__ : Select the instrument.
    *  __Detail__ : ON/OFF of the detailed view of the FOV.
-- __PA__ : Position Angle [deg]  
SupCam : North is Up=90deg, East is up=0deg (on zview)  
HSC : North is Up=-90deg, West is up=0deg (on zview)  
Other : North is up=0deg, East is up=90deg
    *  __Flip__ : Flip (mirror) the finding chart.

- __SIMBAD__ or __NED__ : Database query in SIMBAD or NED to identify objects in the finding chart.  
Maximum object number is 500. Pay attention to the size of FOV. Especially in the case of NED, the number of the identified objects could be huge.((The queried result of NED can be sorted only from the outer edge to the center of the image.)).  
![FC_SIMBAD](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_FC_SIMBAD.png)
    *  __Query__ : Database query via HTTP((A temporary file, /tmp/database_fc.xml, will be created.))。
    *  __Disp__ : ON/OFF of the display of the queried result on the finding chart.
    *  __Auto__ : ON/OFF of the Automatic database query after every new finding chart image retrieving.
    *  __Search Param.__ : Change parameters for database query. You can select the database and change parameters for them.  
![FC_conf](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_FC_conf.png)
-- __Proper motions__ of each query object can be displayed when you queried on SIMBAD.  
&color(green){The gree line and dot}; shows the proper motion from 2000 to the observing date (the date specified in [[Main Window>#rda4dff8]]).  
__OPE Def.__ in [[Finding Chart TAB>#e4c7cbd5]] makes a definition considering the shift by proper motion (The green dot point in the image).  
    ![FC_ProperMotion](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_FC_ProperMotion.png)  
    (The image shows the case of Barnard star.)

*  __Action__  
    ![FC_Action](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_FC_Action.png)
    *  __Save as PDF__ : Save the char to PDF.
    *  __Print Out__ : Print out the chart.
    *  __Show Help__ : Display helps for Finding Chart Window.
    *  __Quit__ : Close this window.

###  Mouse click and wheel scroll [#a58c6675]
    *  Left click (only with queried objects display) : Select a queried object.
    *  Center click : Move the clicked point to the center.
    *  Right click : Show the distance between the clicked two points (the third click to clear the display).
    *  Wheel scroll : 5-step magnification around the cursor.
    *  ALT + Wheel scroll : 5-step magnification w/o moving the center.
    *  SHIFT + Wheel scroll : Rotate the position angle with 5-degree step.
    *  CTRL + Wheel scroll : Rotate the position angle with 1-degree step.

##  AD Chart Window [#h0da25cb]  
![AD](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_AD.png)  
Display of the Atmospheric Dispersion (AD) Chart.
*  __Action__
    *  __Quit__ : Close AD Chart Window.
    *  __Redraw__ : Redraw the chart (Automatic redraw every minute).
*  __Instrument__ : Select the following instrumental condition.
    *  __ImR / InR__ : The fixed position angle using Image Rotator or Instrumental Rotator.
    *  __HDS (w/o ImR)__ : NsOpt HDS w/o Image Rotator (The position angle automatically calculated every minute).
    *  __HDS (zeinth)__ : NsOpt HDS w/Image Rotator zenith mode (The position angle automatically calculated every minute). For UV observation.
*  __Wavelength__ : Wavelengths for observation and guiding [&#197;].  
The light with the long wavelength is displayed with &color(red){red};, and the shorter wavelength is displayed with &color(blue){blue};.
*  __Seeing__ : Seeing size of the star [arcsec].
*  __Plot__ : The size of the chart [arcsec].

##  Properties Window [#ye50eee5]
The setups will be stored in ~/.hskymon and reflected at the next start up.

###  Observatory [#af0e1028]
Setup for observatory condition. The default is of course __Subaru Telescope__.
But, you can adopt this program to the other telescopes.  
![Prop_Observatory](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Prop_Observatory.png)
*  Some of main telescopes in the world are registered and can be selected. Furthermore, you can add a new telescope manually.
*  The slewing speed of the Subaru telescope is 0.5 deg/sec for both of Az. and El.
*  Pointing Analysis Correction is not necessary in usual case.

###  AllSky Camera [#n3b68d44]
Configuration for AllSky Camera. The default is CFHT ASIVA (Mid-IR).  
![Prop_AllSky](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Prop_AllSky.png)
*  Some of cameras in the world main telescopes are registered here.
But, you can add a new camera.
*  Specify X and Y pixel for the zenith, diameter to the horizon, rotation angle for the north is up in the image.
*  The default update interval is 120 sec.
*  20 downloaded images are stored on memory not using temporary files (except the latest one) in default.

###  Atmospheric Dispersion [#ndcbb0e7]
Parameters for Atmoshperic Dispersion calculation.  
![Prop_AD](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Prop_AD.png)

###  Object List [#mb9a6e12]
Display parameters for Object List ([[Main Target TAB>#x3c77041]]).  
![Prop_List](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Prop_List.png)

###  Telescope Status [#v2dc3905]
Parameters for Gen2 status server Gen2 (only w/XMLRPC option).  
![Prop_TelStat](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Prop_TelStat.png)

###  Browsing [#f99fae7a]
Paramters for Browsing and Network access.  
![Prop_Browsing](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Prop_Browsing.png)
*  No browser setup in Windows（using the system default browser).
*  Skyview RGB composite in Finding Chart can make faked color images using any 3-band image sources in SkyView.
Its sources can be selected here.

###  Color/Font [#d7e809f2]
Setups for colors and fonts used in [[Main Window>#rda4dff8]].  
![Prop_Color](http://rosegray.sakura.ne.jp/pic/hskymon/hskymon_Prop_Color.png)

