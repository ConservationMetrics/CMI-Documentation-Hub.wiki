**Auditor Script Set Up**

Open Github desktop and sync with CMIAuditor.  This will update all auditor files so that you are using the latest version, stored on the D drive. 

Open the matlab script: CMI_TrainingData_TrainingScript.m located on the dropbox at 

``
D:\CM,Inc\Dropbox (CMI)\CMI_Team\Analysis\2017\CMI_TrainingData_2017\Matlab scripts
``

This script is set up as an introduction to auditor.  


The top 5 lines set the directory to the auditor files located on the D drive and set up a global probability file.  Lines 8-11 set the paths to the fig files to be audited.  Lines 14-21 set the model path, set the probability file, and create a save tag. To look up model paths and associated model settings use the spreadsheet `Audit settings by species.xlsx` located at `D:\CM,Inc\Dropbox (CMI)\CMI_Team\Analysis\Work_Flow_and_File_Protocol`.  This top portion of code usually also contains notes about the model, auditing thresholds and auditor settings.  For example a threshold of .95 means that only the top 5% of each fig will need to be audited.  Top and Bottom are brightness and contrast settings.  Auditing thresholds, brightness and contrast are chosen at the time of the model creation and also located in the Audit settings spreadsheet. This top block of lines needs to be run every time you open a fig. 

Lines 34-37 will run the model on the figs.  NOTE that this only needs to be done once (not every time you open the figs, just the first time). Running the model creates a `.mat` file with the name of the fig and the tag (`dnnTag`) for that specific model. You will have a separate `.mat` file for each species/model you run.  

******Opening a Fig******

After the top portion of code is run, each matlab auditor script will have a section for each stream of data.  Each section will contain the name of the specific fig to open and the directory to use (left or right channel).  It will also contain the probability file associated with that fig.  

`labelFigByClassProb` labels every window in the fig above a certain probability as a "1", so that you can sort windows to be audited to the front of the fig.  This can be edited for the probability threshold for that model.  NOTE: Only run this line the first time you open the unaudited fig. 

`auditor(dirName, strrep(figName, '.fig', ''));` opens the unaudited fig.  This may take a moment, depending on the size of the fig. 



 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/Auditor1.PNG)
_Auditor Main Window_

**Navigating the Auditor window**

When the fig opens it will be in chronological order, or the order the wav files are sorted into in the folder.  The window that appears has 16 spectrogram windows, each 2 seconds long.  The numbers on the left represent the top and bottom specifications at the beginning of the auditor scripts. After typing in the specified numbers press enter, and you’ll see the brightness and contrast change in the spectrogram.  Click the check box to keep these settings as you scroll through different pages.  The top of the auditor window will tell you the fig name and the page number you are on.  Each 16 windows is considered a page. 

To scroll through pages you can use the scroll bar on the bottom or use keyboard shortcuts lowercase `a` and `d` or `<-` and `->` to move backward and forward 1 page, respectively.

`Ctrl + g` opens a navigation window, allowing you to navigate to particular pages, window IDs, times, etc. (Some of these tools don't work quite right...)



 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/NavigationTool.PNG)

_Navigation Tool_



Left click selects a window.  It will be outlined in red if it is selected, like the top left window in the image above

Lowercase `f` will show the model probability (according to probFile) of the selected 2s window in the matlab command window.

To listen to a 2s window, double click on that window. 

To expand a 2s window right click on it.  This will open a new window with 4s of that sound file showing 

 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/ExpandedView1.PNG)

_Expanded View of Sound file_



From an expanded view, the `-/_` key on the keyboard or the `–` key on the number pad will zoom out further in time in the sound file

From an expanded view, the `=/+` key on the keyboard will zoom in further in time in the sound file

From an expanded view, Left Click plays the sound of the current view.

From an expanded view, lowercase `e` saves the current view in `.fig`, `.jpg`, and `.wav` formats. These are saved in `D:/CM,Inc/CMIAuditor` and should be moved to a project directory at the earliest convenience.  They will appear in the left hand side of the matlab command window in the current folder and can be easily moved from there. 


**Feature View**

`featureView('classProb')` – will plot the probabilities of the data based on how the fig is currently sorted



 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_TimeOrder.PNG)
_Feature View graph of probability in time order_


This is how a plot generally looks when sorted in time order. Probability is on the y-axis, plot number is on the x-axis.  Each dot represents a 2s window. The pink dots are 1’s and represent the labels created by `labelFigByClassProb` (line 50).  In this case, everything above the probability .95 is labeled as a 1, and needs to be audited.  All of the other 2s windows are unlabeled

You can zoom on this plot using the zoom in and out tools on the top of the image.  Click the zoom in button will allow you draw a box around the area to zoom into




 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_ZoomingBox.png)
_Box for zooming in feature view graph_





![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_Zoom1.PNG) 

_Feature View zoomed in_


Unclicking the zoom button and pressing lowercase `r` will redraw the window
From the zoomed in window, unclicking the zoom and then double clicking a point will navigate the auditor screen to the page containing that 2s window and select it in red for you

**Sorting**


`auditorSort(probFile,'5'); sortPlots` – This sorts all of the 2s windows based on probability, highest probability to lowest.  Thus, page one will contain the windows with the highest probability. 


 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/Auditor2_Probability.PNG)
_Auditor window page 1 sorted by probability_

This window shows page one of the HAPE test data, you can see all of these highest probability windows do contain HAPE calls.  Sorting by probability can be useful when auditing, as it may allow you to quickly audit the very clear (very high probability) windows in a row.  

**Rating Windows**

For Auditing, we generally use `5` for a true call (the call of the species of you are looking for) and `0` for a false positive There are a few ways to audit calls:

Left Click selects a window. Once an individual window is selected,  you can rate it by hitting any number key.  After you type a number (for example 5) that rating will be displayed above the window and the next window will automatically be selected.  You can through this way and hit either `d` or  `->` to move to the next page

The up arrow key will move the selected window back one, and the down arrow key will move the selected window forward one.  

Typing lowercase `v` rates every window on the current page 5 and moves to the next page.

Typing lowercase `x` rates every window on the current page 0 and moves to the next page.

You can change these shortcut keys using the script in the auditor folder config_default.m.

`Shift + [number]` rates every window on the current page [number] but does not move to the next page. This is most useful when you have a page that has, say, 14 calls and 2 false positives since it enables you to rate as many events as possible in as few keystrokes as possible.

If you reopen your feature view you will see that the windows now plot as a probability curve.  All of the 1s are now at the top of the curve.  Any windows you rated will now also be colored differently in the curve


 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_ProbabilityCurve.PNG)
_Feature view graph of probability sorted by probability_

Zooming in to the top of the curve will show your ratings more clearly



![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_Zoom2.PNG) 
_Zoom of probability in feature view_

In this example I have labeled more than 100 windows as 5s.  If I want to go to the window I left off auditing on, I can simply double click the first 1 or the last 5. This is a useful way to navigate throughout your files but not lose your place in auditing

**More Sorting**

To resort your windows in time order use the command `auditorResetDisplay`

To sort by rating use `auditorSort('rating', {'1','5','0','NaN'});sortPlots` 

This will sort the 1s to the front, then the 5s, then the 0s, and then the unlabeled windows.  This is useful after an auditorResetdisplay because it will keep your rated windows in chronological order.  In this way you gain context while auditing.  For example you may have whole pages that are 5s and whole pages that 0s, making auditing faster.  

If look at your feature view now  you will see all of the ones are in the front, but still in chronological order.  Note, you can either leave featureView open and just redraw the plot after resorting, or you can open `featureView(‘classProb’)` again if it was closed 

![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_Time_Rating.PNG) 
_Feature View sorted by rating and time_

You can also sort by rating and then probability with the following code. This will sort the ratings to front again like above, but will then sort each rating category by probability, rather than time. 

`auditorSort('rating', {'1','5','0','NaN'});auditorSort(probFile,'5'); sortPlots`


![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_Zoom3.PNG) 
_Feature View zoom in of rating and probability_

You can rate or unrate selections using the featureView window.  For example, if you wanted to rate every window from .9 to .95 as a ‘2’ or relabel something from 5 back to NaN. 
In the feature view window make sure no buttons are selected (zoom etc).  press `ctrl+t`
A window pops up in which you can type what you would like to rate the new windows as. You can put anything in here, NaN will unlabel a selection
 
Select OK and you will get cross hairs. Single click the beginning of the selection to tag, then single click the end of selection to tag.  The window will then zoom out and redraw with the new tags.  In the image below the green dots are the ones retagged as 2s.
 

![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/FeatureView_TagSelection.PNG)
_Feature View after tagging 2s_

You can create a spectrogram of the entire data stream using featureView(‘energy2d’)`

 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/Energy2d.PNG)
_Energy2d spectrogram_

The window that pops up is essentially a spectrogram of the entire data stream in that fig.   You can navigate using the zoom options and double clicking on the spectrogram will take you to the associated window in auditor, same as the featureView with probability

There are other useful ways to sort based on the features present in the window.  These are located in the script in the auditor folder called `auditorSortControl.m`  
This script has a series of different sort options, things like harmonics, tone, energy burst etc.  If for example you want to sort for tones between 1000Hz and 2500Hz, you could use the line:
`auditorSort('tone', [1000 2500], 1);sortPlots`


 ![](https://github.com/ConservationMetrics/CMIAuditor/blob/master/Wiki_Images/SortControl_Tone.PNG)
_Auditor window page 1 sorted by tone_

The above window is page one of the tone sort
Using auditor sort control, you can also sort for different features and give them different weights.  For example if you wanted to sort for both a tone between 1000Hz and 2500Hz and an energy burst between 5000 and 6500Hz you could use:

        auditorSort('tone', [1000 2500], 1);
        auditorSort('energyBurst', [5000 6500], 1);sortPlots
 
You can sort using any number of combinations, just make sure sortPlots is the last command run (its at the end of the script also).  The number following the frequency range corresponds to a ranking or weight.  In the above example the tone and energyBurst sorts are both ranked one, but you could sort with tone as a higher ranking and get a different sort order

       auditorSort('tone', [1000 2500], 10);
       auditorSort('energyBurst', [5000 6500], 1);sortPlots

In this example the tone is rated as a 10 and the energyBurst as just one
The `auditorSortControl.m` script can be very useful when looking for new species in a data set

**Spectrogram Parameters**

Most CMI data is collected as 22kHz data and we view it as a spectrogram of 11kHz with an FFT of 512.  If for some reason you have data collected at a different sample rate it may be useful to use a different FFT.  It also is sometimes useful to be able to zoom into a frequency band of a spectrogram.  Both of these things are edited in the `getParameters.m` script in the auditor folder.  
The FFT is controlled in line 19.  The default is 43.0664 which corresponds to 22050/512.  To look at different frequencies, divide by 512.  For example an 8kHz sample rate divided by 512 is 16.6250.  Replace 43.0664 with 16.6250 and save the script.  In the auditor window, move forward a page for the settings to take effect. 
To change the frequency settings, adjust them in lines 36 and 37 to whatever frequency you’d like to view. Save the script and scroll forward or backward in auditor for the saved changes to take effect.  

 **Saving an Audited Fig***

In order to save the audited fig with all of your ratings use the auditorSaveProject command.  This will save the audited fig with a new name, so as not to write over the original fig.  The new name will be Fig_saveTag.  
If you want to save the audited fig as something else use the below script using whatever naming scheme you’d like
`auditorSaveProject(dirName, strrep(figName, '.fig', '_SaveName'));`


**Closing a fig**

To close a fig run 

`delete(gcf);delete(gcf);delete(gcf);`

If you forget to use this line and close via the X on the auditor window, your audits will be saved to the same folder your fig is located in with the `FigName_bkp.fig`.  This bkp file is a backup.  It can be reopened and saved with the correct save tag, and then deleted. ALWAYS DELETE YOUR BKP FIGS! They will mess up our process later. 

**Opening an Audited Fig**
 
To open an audited fig rather than an unaudited fig place the saveTag in the auditor line:
`auditor(dirName, strrep(figName, '.fig', saveTag));`

