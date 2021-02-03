# imFigsFromStreams
`info = imFigsFromStreams(mainDir, outDir)`

Finds subdirectories of mainDir containing image files, and creates a fig file and feature file under outDir (same as mainDir by default).
mainDir can be a directory path (E:\foo\bar) or a text file containing a list of subdirectories (e.g., produced by findExts and writePathsToFile)

# imAuditor
`imAuditor(workingDir, sessionId, imDir)`

# imAuditorSort
`imAuditorSort(type, loc, weight, hMain)`
`auditorSort( type , [xmin xmax ymin ymax], weight );`

## Sort types:
- 'energy' 'energyBurst' 'energyPeak' 'tone' 'harmonics' 'tonePulse'
- 'sweepUp' 'sweepDown' 'pulseTrain' 'pulse' 
- 'rating' 
- 'flux' 'flux_sensitive' 'burst' 'level' 'level_absolute' 'click' (quality metrics)
- 'energy2D'

# imFig2csv
`out_events = imFig2csv(inFile, outDir, fileNameFmt, probFile, classLabel)`

# imFig2csvBatch
`info = imFig2csvBatch(mainDir, outDir, matcher, fileNameFmt, probFileMatcher, classLabel)`

Finds subdirectories of mainDir containing fig files, possibly matching the string in the matcher input (optional) and creates a csv file under outDir (same as mainDir by default). *_init.fig files are ignored.
The fileNameFmt, if specified, is used to interpret the date in the corresponding image file names (see imFig2csv).

mainDir can be a directory path (E:\foo\bar) or a text file containing a list of subdirectories (e.g., produced by findExts and writePathsToFile)

matcher (optional input) is a string, for example 'dnn'
