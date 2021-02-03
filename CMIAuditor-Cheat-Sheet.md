# Auditor Keyboard Shortcuts
* NOTE: Shortcuts are case sensitive! If you have caps lock on and press `V`, nothing will happen.

* `a` and `d` or `<-` and `->` navigate between pages.

* `v` rates every window on the current page `5` _and_ moves to the next page.

* `x` rates every window on the current page `0` _and_ moves to the next page.

* `Shift` + `[number]` rates every window on the current page `[number]` but does _not_ move to the next page.

* `  removes the rating from the window you have selected.

* `Left Click` selects a window. This can be used to rate individual windows by hitting any number key.

* `Double Left Click` plays the sound of the window in question.

* `Right Click` opens up an expanded view of a window (ie the window + the second before and second after).

* From an expanded view, `+` and `-` zoom the view in and out, respectively.

* From an expanded view, `Left Click` plays the sound of the current view. 

* From an expanded view, `e` saves the current view in `.fig`, `.jpg`, and `[audio format]`. These are saved in `D:/CM,Inc/CMIAuditor` and should be moved to a project directory at the earliest convenience.

*  `Ctrl` + `g` opens up a navigation window, allowing you to navigate to particular pages, window IDs, times, etc.

* `f` will show the model probability (according to `probFile`) in the matlab command window.

* Using a keyboard shortcut to increase or decrease volume will rate a window 0 as if you had pressed the `0` key. DO NOT USE KEYBOARD SHORTCUTS TO CHANGE VOLUME WHILE YOU ARE CLICKED IN THE AUDITOR WINDOW.

# FeatureView Keyboard Shortcuts

* `r` will redraw the window, updating any ratings or sorting you have done.

* `Double-Click` will move your auditor window to the event clicked on

* You can use the magnifying glass buttons on the toolbar to zoom in and out, either by centering on a point with a `double-click` or clicking and dragging a box.

* You can use `Ctrl` + `t` to change large numbers of ratings at once. Put a number or 'NaN' into the box that pops up, then click on the top left and bottom right corners of an invisible box on your plot.

# Example Script

## Top of the script
```
cd 'D:\CM,Inc\CMIAuditor'
auditorPath

modelPath = '[path to your model]'
dnnTag = '[output tag for running your DNN]'
saveTag = '[identifier for saving audited figs]'
dir1 = '[directory where your figs are stored]' 
dnnClassifyBatch(dir1, modelPath, dnnTag)
```

## Audit a fig
```
figName = '[your fig name].fig';
dirName = fullfile(dir1, strrep(figName,'.fig','')); #note the full path to the directory containing your fig

probFile = fullfile(dirName, strrep(figName, '.fig',['_dnnClass' dnnTag '.mat'])) #note the path for your model output file
auditor(dirName, strrep(figName, '.fig', '')); #open your fig
auditorSort(probFile, {'5'});sortPlots #sort all 2-second windows in descending probability order

# THEN DO YOUR AUDITING

auditorSaveProject(dirName, strrep(figName, '.fig', saveTag)); #save your now-audited fig with the saveTag established above
delete(gcf);delete(gcf);delete(gcf); #close any open windows
```

# Tips