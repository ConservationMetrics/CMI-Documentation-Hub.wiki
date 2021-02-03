```
fname = '/mnt/NAS4_20Nov15/Images/Duke_Turtles_2016/CMI_AnalysisData/DukeTurtles_TagData.txt'; 
labelInfo = createDukeTurtleLabels(fname, 50, 50, 30, 30, 10); 
[data, label] = createWindowedImageData(labelInfo, 'DukeTurtle', 0.85, labelInfo.labels); 
re = trainCnnStack('DukeTurtle_train.mat','DukeTurtle_test.mat','DukeTurtle_info.mat'); 
```

