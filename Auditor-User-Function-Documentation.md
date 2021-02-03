# analyzeStream
`analyzeStream(workingDir, sessionId, wavDir, inputFmt)`

Computes metrics to analyze a file stream, saves and plots results

Usage options:
- Starting from a file stream, create a fig file and csv output with metrics, and plot analyzeStream(workingDir, sessionId, wavDir) 

- Starting from a fig file, add metrics and csv output, and plot analyzeStream(figFilePath) 

- Starting from the open auditor session, plot metrics, only compute if they don't exist analyzeStream

- Starting from an open auditor session, plot metrics and force re-computation analyzeStream(1)

# analyzeStreamBatch
`analyzeStreamBatch(mainDir, inputFmt)`

Computes metrics to analyze a batch of file streams within subdirectories within mainDir, saves results

### Usage: 
- analyzeStreamBatch(mainDir) 

- Using custom date format in wav filenames (e.g., 'site_yyyymmdd_HHMMSS'): analyzeStreamBatch(mainDir, inputFmt) 

# auditor
 `auditor(workingDir, sessionId, wavDir)`

Opens figs or creates new figs

### Usage: 
-  if no `wavDir` is specified, it will open a fig or fail to create a fig. You can specify a saved version of a fig using `saveTag` eg `auditor(dirName, strrep(figName, '.fig', saveTag));`

- if you are using `auditor()` to create a new .fig file, you need to specify a `wavDir` containing your sounds.


# auditorExportClips
auditorExportClips(outputDir, sessionId, labels, sourceFile)

### Examples:

From current open Auditor, exports only plots labeled 5 or 4 into model1/AF008.fig
> auditorExportClips('model1', 'AF008', {'5', '4'});

From saved file Strike/AF001.fig, export only plots labeled 5 into model1/AF008.fig
> auditorExportClips('model1', 'AF008', '5', 'Strike/AF001.fig');

# auditorImportRatings
`auditorImportRatings({fig1, fig2, ..., figN}, labels)`

Imports ratings from one or more Auditor fig files into the open Auditor. Ratings join based on sound file name and offset from the start of the sound file.
Importing happens iteratively starting from the first listed file.
At each iteration, conflicting ratings will resolve in favor of the new file.

`{fig1, fig2, ..., figN}`: Path to each of the fig files (cell array of strings)

`labels` (optional): Only merge clips with these labels 

### Examples
Import from one file:
> auditorImportRatings('dir1/file1.fig')

Import from two files, grabbing only labels '5':
> auditorImportRatings({'dir1/file1.fig','dir2/file2.fig'},'5')

Import from three files, grabbing labels '4' and '5':
> auditorImportRatings({'dir1/file1.fig','dir2/file2.fig','dir3/file3.fig'}, {'4','5'}) 

# auditorMapRatings
`auditorMapRatings('rating1', 'rating2')`
- changes all `rating1` to `rating2`
- ratings do not necessarily need to be numeric.
- to remove ratings, simply make `rating2` an empty string-`''`
# auditorMerge

# auditorPath
- loads some important utilities from the repository, should be run after `cd "D:/CM,Inc/CMIAuditor"` at the beginning of every fresh Matlab session

# auditorResetDisplay
- undoes any sorting that has been applied to the open fig file, and resets it into time-order

# auditorSaveProject
- saves, but **does not close** the currently open fig. Generally after an audit, you will save a .fig with a tag to note what species it has been audited for: `auditorSaveProject(dirName, strrep(figName, '.fig', saveTag));`

- to close an open fig you need to run `delete(gcf)`

# auditorSort
`auditorSort( type , [freq_low_Hz freq_high_Hz], weight );`
- changes the order of plots in auditor viewer based on specified inputs:
## examples
- `auditorSort('rating',{'4','3','1','2','0','5'})` would sort rated windows to the front of the viewer in the order specified; all unrated windows would be after rated windows in unsorted order
- `auditorSort('harmonics',[4000 5500],1)` would sort all windows by the harmonics feature between 4000 and 5500 Hz to the front 
- `auditorSort('pulseTrain', [5600 7250], -10);` would sort **against** having a pulseTrain between 5600 and 7250 Hz (events at the front will have the lowest pulseTrain values in that frequency range)
- `auditorSort('probFile, ['5'])` sorts by the probability that each event is a '5' or positive.
- `auditorSort('hour', {'23', '22', '18'}) would sort all events in hour 23 in time order, then all events in hour 22 in time order, then all events in hour 18 in time order, then all other events in time order

## usage notes
You can use any number of `auditorSort` statements in sequence to create combined sorts, including weighting so you might have a sort for harmonic with weight 1, a sort for pulseTrain with weight 2, and a sort for energyBurst with weight -1. All weights are relative, so if you only have one `auditorSort` statement it won't change results if its weight is 1 or 100. No sorting will actually be executed until you run `sortPlots`.

# auditorSortByClassProb

# auditorSortByData

# auditorSplit

# auditorSubsample

# auditorSortByTime
`auditorSortByTime`
Changes the order of plots in auditor viewer based on chronological order

# changeWavDirBatch
`changeWavDirBatch(mainDir, oldStr, newStr, matcher, oldExt, newExt)`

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


# compareAudits
`compareAudits(workingDir, session1, session2, sessionOut, id1, id2)`

### Description
`compareAudits` looks at two iterations of the same fig and compares their ratings. If you feed it a `fig_audit_NESH_Alice` and a `fig_audit_NESH_Bob`as your `session1` and `session2`, it will spit out a `sessionOut` (eg `fig_audit_NESH_compare_Alice_Bob` and will flag any events where Alice and Bob gave the event different ratings with a new rating, eg 'c-> Alice:4 Bob:3' for an event that Alice rated 4 and Bob rated 3. 


# convertAudioDirs
 `convertAudioDirs([numWorkers], [inputPath], [outputPath], [inputFormat], [outputFormat], [deleteOriginals])`

- converts all audio files in `inputPath` that are of filetype `inputFormat` to files of type `outputFormat` in `outputPath, preserving file structure.

- `numWorkers` parallelizes the process. If you're running this on the server, you should use 8. If you're running this on a CMI custom workstation, the number is *probably* 6, but you can confirm this by opening up the Windows task manager and going to the "Performance" tab.

- most commonly used to convert .wav files to .flac

- protocol is to copy all files from `inputPath` to `outputPath` before conversion so that if files fail they will still be present in their original format. This means you must ensure that there is sufficient space to copy all your files onto whatever your destination volume is.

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

# countLabelsByClassProbBatch
 `countLabelsByClassProbBatch([dirName], [figList], [modelTag], [threshold], [outCsv], [classLabel], [mode])`

- counts how many things you have to audit for a certain model and threshold
- `figList` should be a list of fig names to look at (EX: `figList={'HAW01','OAH03'};`)
- outputs a csv to the CMIAuditor directory with number of events to audit for each fig
- `mode` should be `'>'` or `'<'` for above or below your threshold


# countTrainingLabels
`[count, labels] = countTrainingLabels(figFilename)`
`[count, labels] = countTrainingLabels(dirName)`
Returns a table of all labels in a given fig, or in all figs in a given directory, and how many events have each label

# dnnClassify
- This function has been replaced by `dnnClassifyFeatures` and should be deleted--until then, look at the documentation for that function!

# dnnClassifyBatch
`dnnClassifyBatch(dir1, modelPath, dnnTag)`

- runs `modelPath` on all the figs in `dir1`, returning a `.mat` file in each fig directory much as `dnnClassify` would

# dnnClassifyFeatures
`dnnClassifyFeatures([fig(s) to be classified], [model location], [model output tag])`

- runs a given model on the given file streams (you can input a list of figs).

- will output a `.mat` file named with `'_dnnClass_[model output tag]` into the same directory as the fig you want classified. You do not need to include '_dnnClass_' in your model output tag.

# dnnSensitivityPlot

# doJob

# exportDuplicateClips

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

# featureBasedRating

# fig2csv
`out_events = fig2csv(inFile, outDir, fileNameFmt, probFile, classLabel)`

Takes the fig file specified by `inFile`, and spits out a csv in `outDir`. uses `fileNameFmt` to determine location, and date/time information from each individual file in the filestream. `probFile` and `classLabel` can be used if you want to put probability information in your CSV.

# fig2csvBatch
`info = fig2csvBatch(mainDir, outDir, matcher, fileNameFmt, probFileMatcher, classLabel)`

Looks for all fig files in `mainDir` that have `matcher` as part of their file name, and runs `fig2csv` on them.

You can give `fig2csvBatch` a .txt file with a list of figs that you want to fig2csv!

# figsFromStreams
`info = figsFromStreams(mainDir, outDir)`

Creates a .fig file, a feature file, and an _init file in `outDir` for every subdirectory of `mainDir` that contains audio files (.wav, .flac. or .aif)

# fileStreamFromFigs

# findExts

# findFigFiles

# findFiles

# findMatch

# findMatchingFiles

# flacAndSplit
` failures = flacAndSplit('/path/to/input/dirs','/path/to/output/dir');`
Note: must be run on the server via either SSH or submitJob. 

## Usage

Splits audio files, unless 'false' is added as a third input. Will set up directory structure in a flat way: 
```
/path/to/output/dir/dir1
/path/to/output/dir/dir1_BACKUP
/path/to/output/dir/dir2
/path/to/output/dir/dir2_BACKUP
```
will spit out a "failures.txt" if any files failed, and a "conversion_log.txt" with additional log information.  
# getParameters

# importLogEvents

# importRfcxEvents

# importXbatEvents

# ingestImagesForTraining

# labelFigByClassProb
`labelFigByClassProb([figPath], [probFile], [label], [], [relationship], [threshold])`
* `figPath` and `probFile` are both file paths.
* `label` is the label to be applied to a set of events. The commonly-used label is '1'.
* `relationship` is whether the function is looking at events `'>'` or `'<'` the threshold
* `threshold` is a probability threshold 

# loadGuiData

# logEvents2Fig

# moveFilestream

# parConvertAudioDir

# prob2csv

# rankFeatureClassInfo
`info = rankFeatureClassInfo(figFile, freq, label1, label2, ..., labelN)`
* takes in a saved `figFile`, a frequency range, and a set of labels and returns a matrix of features that can be used to sort and distinguish events with `label1` from events with `label2`. Each feature will also have a frequency range and a weight, which can then be applied in a call to `auditorSort()`. This function is useful in model building when attempting to find additional positive examples. 

# ratingsCount

# readPathsFromFile

# readXbatCsv

# setWavDir

# sortPlots

# subsampleWavs

# treeBasedDNN

# treeBasedDNNSearch

# writePathsToFile
