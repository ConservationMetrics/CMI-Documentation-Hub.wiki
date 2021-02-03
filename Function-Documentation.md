# changeWavDirBatch
    changeWavDirBatch(mainDir, oldStr, newStr, matcher, oldExt, newExt)

### Description
`changeWavDirBatch` does a string search and replace within the wavDirs of a batch of figs. It finds subdirectories of `mainDir` containing fig files, possibly matching the string in the `matcher` input (optional) and does a search and replace of sub-strings in the wavDir, changing any instances of `oldStr` to `newStr`. It also allows you to reroute figs to a different file format with optional inputs `oldExt` and `newExt`. Use wisely!
### Examples
    info = changeWavDirBatch('\\NAS1\NAS2_9Oct14\Figs\NFWF_CINP_ASSP_2014','NAS2_9Oct14\Sounds\NFWF_CINP_ASSP_2014','NAS2_9Oct14\Sounds\NFWF_CINP_ASSP_2014_R2_FLAC',[],'wav','flac') 
    info = changeWavDirBatch('\\NAS1\NAS2_9Oct14\Figs\KESRP_Strike_2013_R2','FLACs\KESRP_Strike_2013','KESRP_UMP_2013_FLAC') 
    info = changeWavDirBatch('\\NAS1\NAS2_9Oct14\Figs\KESRP_Strike_2013_R2','FLACs\KESRP_Strike_2013','KESRP_UMP_2013_FLAC','_audit_Strike_26Feb15_V13_8')
### Required Inputs
`mainDir`: directory you want to look in for figs (directory path OR text file containing a list of subdirectories - like that produced by findExts and writePathsToFile)  
`oldStr`: string to search for  
`newStr`: string to replace with  
### Optional Inputs
`matcher`: only look for figs that contain this string  
`oldExt`: extension of files that the fig was looking at (e.g. 'wav')  
`newExt`: extension of files that you want the fig to look at (e.g. 'flac')  
### Outputs
You must assign to an object for the changes to save--the object will get a list of figs found.


# convertPath
     convertPath(pathIn)
### Description
`convertPath` converts a path you give it from Linux-compatible to Windows-compatible. If you give it an already Windows-compatible path, it will just spit it right back out (and not break).
### Examples
     convertPath('/mnt/NAS4_20Nov15/Sounds/KESRP_UMP_Clips/2016')
     convertPath(uD.wavDir)
### Required inputs
`pathIn` : the path you want to convert   
### Optional inputs
None!
### Outputs
`pathOut` : the converted path


# exportLabeledClips
    exportLabeledClips(fileName, labels, outDir, padSeconds, makeImage)
    exportLabeledClips(labels, outDir, padSeconds, makeImage)
### Description
`exportLabeledClips` can be used to save audio clips matching one or more given labels from a .fig file or an open Auditor session. Images of spectrograms corresponding to each clip are also exported by default. Outputs are named '
### Examples
    exportLabeledClips('path/to/file.fig', {'2','5'}, 'path/to/output/folder')
    exportLabeledClips('5', 'path/to/output/folder')
    exportLabeledClips('5', 'path/to/output/folder'), 10, false)
### Required inputs
`labels` : One or more labels. Can be a single string label (e.g., `'5'`) or a cell array of one or more string labels (e.g., `{'2','5'}`).  
`outDir` : The directory where the output clips will be saved. It is created if it does not exist.    
### Optional inputs
`fileName` : This is the path to a .fig file. This input is excluded if it is desired to use the open Auditor session.  
`padSeconds` (integer) : Clips are padded by this many seconds both before and after the clip. Default: `4`  
`makeImage` (true/false): Save images of spectrograms corresponding to each clip. Note that it takes more time to create images than it does just the audio. Default: `true`   


# prob2csv
     prob2csv(probFiles, csvFile, classLabel, nullLabel)
### Description
`prob2csv` saves a csv with the probabilities of the specified windows from one or more models.
### Examples
```

prob2csv({'\\NAS1\NAS1_2Jun14\Motherships\NIPA\NIPA_CNN_7Jun17_V1\dnnNIPA_V1_TestFigs\NIPA_DNN_Test_V1_dnnClass_NIPA_12Jun17_V1.mat','\\NAS1\NAS1_2Jun14\Motherships\NIPA\NIPA_CNN_7Jun17_V1\dnnNIPA_V1_TestFigs\NIPA_DNN_Test_V1_NIPA_V1_cnnClass.mat'},'D:\CM,Inc\Dropbox (CMI)\CMI_Team\Analysis\2017\BHA_NightParrot_2017\Log_Files\NIPA_CNN_Test_V1_modelProbabilities.csv',{'5','0'},'');

```

### Required inputs
`probFiles` : a list of probFiles from multiple models corresponding to a single fig
`csvFile` : path to where you want the csv spit out
### Optional inputs
`classLabel` : (default '5') a label or list of labels for which you want probabilities; if 'all', `prob2csv` looks for anything besides the `nullLabel`, which MUST be specified in that case.
`nullLabel` : (default empty) a label or list of labels to ignore
### Outputs
csv file with a column for each probFile, labeled with the full path to the probFile


# renameBatWavs
    renameBatWavs(inDir, outDir, siteID)

### Description
This function lives in the `Toolboxes->special` folder, and was created specifically for the Fishing Bat project. It takes wavs that don't have a prefix or date/time in the name and adds whatever prefix you specify, adds date/time pulled from a corresponding .xml file (you must have these in the same directory with the same names as your .wavs!), and moves them wherever you specify. File names become: `prefix_yyyymmdd_HHMMSS_originalname.wav` 
It doesn't delete the original files, and doesn't move the xml files!
### Examples
    renameBatWavs('\\NAS1\Nas5_6Jun16\Sounds\FishingBat_2016_R2_WAV\original\Standard-Gain4\Mviv16_06\audio','\\NAS1\Nas5_6Jun16\Sounds\FishingBat_2016_R2_WAV\R2_WAV\Mviv16_06','Mviv16_06')

or in a loop:

    folderList = {'Mviv16_14','Mviv16_15','Mviv16_16'}
    for i=1:length(folderList)
        inDirI = fullfile('\\NAS1\Nas5_6Jun16\Sounds\FishingBat_2016_R2_WAV\original\Standard-Gain4',folderList(i),'audio')
        outDirI = fullfile('\\NAS1\Nas5_6Jun16\Sounds\FishingBat_2016_R2_WAV\R2_WAV',folderList(i))
        siteID = folderList(i)
        renameBatWavs(char(inDirI), char(outDirI), char(siteID));
    end
### Required Inputs
`inDir`: where your original wavs and xmls live
`outDir`: where you want your new wavs to live
`siteID`: what you want the file prefix to be
### Optional Inputs
None!
### Outputs
Just your renamed sound files in their new home.