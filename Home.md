# Ghidra SRE suite - Creating and Debugging Python scripts in context of Ghidra SRE!

I wrote this guide for anybody who wants to develop python script/extensions for Ghidra SRE suite on Windows OS platform.
I also did not find any detailed guide and help file build in Ghidra SRE "GhidraDev_README.html" could be quite confusing.

It is quite necessary to debug python scripts in context of Ghidra SRE to tune up the script and not to perform blind scripting.
During the installation I found out that there is a bug in GhidraDev extension which is solved by open issue in current version of Ghidra (9.1.2) where it is not possible successfully suspend script execution on breakpoint. 
https://github.com/NationalSecurityAgency/ghidra/issues/1707
https://github.com/NationalSecurityAgency/ghidra/pull/1922

This issue was closed and code relevant to Ghidra extension for Eclipse IDE (GhidraDev 2.1) was modified so one can wait for new release and test it or build new Ghidra extension.
The bug in Ghidra extension for Eclipse IDE (GhidraDev 2.1) is relevant for all version Ghidra 9.1+ so if you want to successfully build the debugging environment you must use Ghidra 9.0.4.
For now here is the possibility which works like charm.

## Installation

1. Download and run Eclipse IDE installer version 2018-12 R: https://www.eclipse.org/downloads/packages/release/2018-12/r

2. Click Menu in right corner --> uncheck Boundle Pools
   Choose Eclipse IDE for RCP and RAP developers and install

3. Launch Eclipse - Select workspace - you can choose default

4. Now you have to download and install Eclipse extension:
   PyDev 6.3.1 - is recommended
   CDT 8.6.0 - is recommended
   
   PyDev 6.3.1 Installing:
   Go to Help --> Install New Software --> Click Add --> Fill Name:Pydev  Location:http://www.pydev.org/update_sites/6.3.1/
   Click Add --> Check All --> Next --> Next --> Accept and Finish

![](https://github.com/Dump-GUY/ghidra_scripts/blob/master/Images/Pydev_Install.PNG)
   
   CDT 8.6.0 Installing:
   Go to Help --> Install New Software --> Click Add --> Fill Name:CDT  Location:http://download.eclipse.org/tools/cdt/releases/8.6
   Click Add --> Check All --> Next --> Next --> Next --> Accept and Finish --> Exit Eclipse

5. Download and unzip Ghidra SRE 9.0.4: https://ghidra-sre.org/ghidra_9.0.4_PUBLIC_20190516.zip
   Run Ghidra and specify location of JDK home directory: example:C:\Program Files\OpenJDK\openjdk-11.0.7_10
   Click Edit --> Tool Options --> Eclipse Integration:
   Specify Eclipse Installation Directory (example: C:\Users\XXX\eclipse\java-2018-12\eclipse)
   Click Apply --> OK
   
6. Create New Project in Ghidra.
   Import file and analyze it in CodeBrowser
   Display Script Manager
   Choose any Python Script --> choose Edit with Eclipse (This launch Eclipse IDE)
    
7. In Eclipse IDE
   "GhidraDevUser Consent" Message box pops up to ensure you want to enable opening ports for communication between Eclipse and Ghidra --> 
    Click Yes -->  Allow access if WinDEF firewall pops up.     
    "Unable to open script" message box pops up --> Click yes to create new project "Ghidra Scripting" --> Click Next --> 
    Next (It will link all Ghidra scripts to the project)

![](https://github.com/Dump-GUY/ghidra_scripts/blob/master/Images/GhidraScripting_project_creation%20.PNG)


    Choose Ghidra Installation directory: example "C:\Users\XXX\Desktop\GHIDRA\ghidra_9.0.4_PUBLIC_20190516\ghidra_9.0.4"
    Python Support --> Check enable Python--> Click "+" button --> message box pops up to inform you that Jython interpreter was found boundled in 
    Ghidra installation directory --> Click Yes to use it--> Finish.
    "Python not configured" message box pops up --> Click Manual config --> choose Pydev/Interpreters/Python Interpreter --> click New and 
    fill: Interpreter Name: Python  
          Interpreter executable: (Path to python 2.7) example: C:\Python27\python.exe  --> click OK --> click Apply --> Apply and close
    Default Eclipse Preferences for Pydev message box pop up --> click OK
        
8. Click GhidraDev Tab --> Choose Link Ghidra --> ensure that Ghidra Install directory is properly filled --> click next --> Choose Java Project
   "GhidraScripts" --> Next--> ensure that Python support is properly filled and Jython interpreter is located --> Finish


Choose script you want to debug, add some breakpoints and execute option Debug As --> Ghidra. Ghidra will be launched - choose file and run CodeBrowser.
Run script which you want to debug and where you added some breakpoints via (Display Script Manager). Eclipse suspend execution of Script on your first Breakpoint.

    
For developing your own Ghidra scripts I would recommend to put them in the "User Home Script Directory" --> example "C:\Users\XXX\ghidra_scripts"
You can create new script via GhidraDev tab --> new --> Ghidra Script

![](https://github.com/Dump-GUY/ghidra_scripts/blob/master/Images/NEW_Script_debug.png)

For your pleasure --> Click Window in Eclipse --> Preferences --> General --> Appearance--> Theme --> Dark --> Apply and Close
    
Happy Scripting :)

