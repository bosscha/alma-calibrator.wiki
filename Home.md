# ALMA-CALIBRATORS 

Wiki to give the evolving documentation about scripts and notebook to reduce and analyze the ALMA calibrators (mainly radio galaxies).

Scripts and setup file to reduce and analyze calibrator source from ALMA observations.

Script for [[CALMA]] project can be downloaded from https://github.com/bosscha/alma-calibrator/

==List of script and how to use it==

I usually do all the work inside a WORKINGDIR and run all the script from there. 

===Preparation===

* Add [https://casaguides.nrao.edu/index.php/Analysis_Utilities analysis_script] inside the machine
* Put all the script inside the WORKINGDIR
* Change one line in calibratoTools.py and calscript.py to add the PATH of /analysis_script

===rundownload.py===

Helper script to make a directory and then download the data using downloadscript generated from ALMA Archive.

* rename the downloadscript by adding _PROJECTNAME before .sh -> e.g. downloadRequest58718394_2012.1.00962.S.sh 
* put it in WORKINGDIR
* run 
<syntaxhighlight lang="python">
python rundownload.py
</syntaxhighlight>

it will create new directory (PROJECTNAME) and then it will download the data and put it on that directory.

===getms.py===
It is hepler script to UNTAR and to run the scriptForPI.py in all /member/ directory in the project:
* this script will untar the project 
* modify scriptForPI.py e.g. problem CASA Version, changing tar.gz -> tgz if necessary. 
* it will search all science/group/member directory and then run the scriptForPI.py one by one
* run in /WORKINGDIRECTORY
<syntaxhighlight lang='bash'>
python getms.py PROJECTNAME
</syntaxhighlight>
it will untar the project, and put the result in directory WORKINGDIR/PROJECTNAME/PROJECTNAME

* Be aware that the script will stop if there is error. If error in untar process -> maybe something wrong with the downloading process. Try to redownload, and then run again.
* If the process stop in one of the ASDM to MS process (using scriptForPI.py), you may want to start not from the untar process.

===extractcal.py===
A helper script to split only the calibrator-MS from the whole MS, and put it in CALIBRATOR directory
* after producing the MS using getms.py script (by running scriptForPI.py) we can split only the calibrator
* this script will check all the ms.split.cal in the PROJECTDIR (if any 7m array, sometime no "calibrated" directory in the member, etc)
* after that it will run the calibratorTools.py to split the MS and put in directory according to the object name and Band.
* before running the script for the first time in a computer, change the file structureFile.par accordingly (especially variable ROOTDIR)
* run
<syntaxhighlight lang="bash">
casa -c extractcal.py PROJECTNAME
</syntaxhighlight>
* it will provide information of all ms.split.cal in that PROJECTDIR
* it will split all the ms.split.cal in the list called: "MSlist_to_be_splitted" 
the result is splitted calibrator MS which are located in WORKINGDIR/CALIBRATORNAME/BAND[BANDNUMBER]/[SPLITTEDMS]

===selfcalscript.py===


[[Category:CALMA]]
* a script to do self-calibration and uv-substract (point source model)
* modify the file selfcal.par before running the script, especially MSNAME and PHASECENTER
* MSNAME can be more than one (write it in 'fullpath' or 'relative path' from the directory you run this script)
* PHASECENTER can be found using listobs first
* run:
<syntaxhighlight lang="bash">
casa -c selfcalscipt.py
</syntaxhighlight>
it will produce clean image, gaintable, etc, in the CALIBRATOR/BAND[number]/
