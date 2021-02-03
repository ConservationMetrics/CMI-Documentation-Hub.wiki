## Step 1: Convert to a flat directory structure containing sensor ID, start and end time for the folder

The new filenames also reflect the sensor name and the time of image capture. The image data itself should be unchanged, except that files that are unreadable (corrupt) are not copied over. Also, in cases where the sensor ID cannot be read, or is of an unknown type (not Reconyx or Bushnell), a unique ID is generated from the original directory name.

`info = reorgImages('/data2/usgs_bts/Lab-Audited','/data2/usgs_bts/train/data', false, 8);`

This took 45 minutes for the 1.2 million images of total size ~400GB on the /data2 SSD, using 8 concurrent processes

For the second argument, for now, it's recommended this remains `false` so that the original images are not automatically deleted. We need to inspect the result and make sure that the original files can be deleted off the working drive.

In the destination top level directory, there will be an `info.mat` file containing information about the old and new files. This is the same data as in the output `info` struct from `reorgImages`. This will be used in other steps of the process to avoid recalculations.

## Step 2: Resizing, cropping, and grayscaling the images

The original images may be large and need to be downsized for a couple of different reasons. First, a smaller size is faster to transfer over the network, but at some size just as effective for viewing. An even smaller size, potentially center-cropped and grayscaled, may be appropriate for building the automatic detector.

`thumbnailImages('/data2/usgs_bts/train/data', '/data2/usgs_bts/train/data_resize_192', 4/3, 192, false, [1 1]);`

This is a producing output images with a 4/3 w/h aspect ratio, with a height of 192 pixels, no grayscaling, and a crop ratio of [1 1] ([widthRatio heightRatio]), which means use the entire image width and height. This took 5 hours on the 1.2 million image 2048x1536 BTS dataset. Using an output height of 720 took 8 hours, indicating the encoding and writing of the new images are significant. 

## Step 3: Creating the imAuditor .fig

`imAuditor('/data2/usgs_bts/audit','data_resize_720','/data2/usgs_bts/train/data_resize_720')`

The process exactly parallels the use of Auditor. Except we want to make sure that for the filestream we use the reorganized and possible moderately resized image version.

## Step 4: Converting label files 

In cases of millions of images, we may only have positive labels for a small subset of the images, rather than all of them. In this case, we will need to map these to the locations of the reorganized files. In this example, there was one file per class, `BTS_filepaths.txt` and `nonBTS_filepaths.txt`, containing a list of file paths for the corresponding class within the top level source directory of `/data2/usgs_bts/Lab-Audited`. 

`mappedBts = mapImageFilename('/data2/usgs_bts/BTS_filepaths.txt','/data2/usgs_bts/Lab-Audited',info.dirs,info.outSubdir);`

`mappedNonBts = mapImageFilename('/data2/usgs_bts/nonBTS_filepaths.txt','/data2/usgs_bts/Lab-Audited',info.dirs,info.outSubdir);`

Having now the mapped names, we create a label file csv that pairs the appropriate labels with the appropriate images, while giving all unlabeled images a label of `'0'`.

`newFiles = unique(cat(1, info.newFiles{:}));`

`[eventTag, allFiles] = makeLabelFileFromSets(newFiles, '/data2/usgs_bts/train/labels.csv', mappedBts,'BTS',mappedNonBts,'nonBTS');`

## Step 5: Implanting the labels into the .fig file

This takes the label file and implants it into the imAuditor .fig file ratings.

`implantImageLabels('/data2/usgs_bts/audit/data_resize_720.fig','/data2/usgs_bts/train/labels.csv');`

## Step 6: Applying a feature definition

`applyImageStackFeatures('/data2/usgs_bts/audit/data_resize_720.fig', 3, '/data2/usgs_bts/train/data_resize_192')`

##Step 7: Creating a training and testing split

`auditorSplit('/data2/usgs_bts/audit/data_resize_720.fig',{'/data2/usgs_bts/audit/data_resize_720_train.fig','/data2/usgs_bts/audit/data_resize_720_test.fig'},'BTS',floor([.8 .2]*3121),'0',floor([8 2]*3121),'rand');`

## Step 8: Exporting features for training

`exportImageStackFeatures('/data2/usgs_bts/figs/data_resize_720_train.fig','/data2/usgs_bts/figs/data_resize_720_train_stack.mat');`

`exportImageStackFeatures('/data2/usgs_bts/figs/data_resize_720_test.fig','/data2/usgs_bts/figs/data_resize_720_test_stack.mat');`

## Step 9: Training a model

`trainFile = '/data2/usgs_bts/figs/data_resize_720_train_stack_small.mat'`

`testFile = '/data2/usgs_bts/figs/data_resize_720_test_stack_small.mat'`

`infoFile = '/home/user/work/sequence/models/cnn_stack_try.mat'`

`result = trainCnnStack(trainFile, testFile, infoFile);`

This trains on `trainFile`, cross-validation tests on `testFile`, and creates `infoFile` which is used for training and running the model. It also creates a `.h5` file and a `.json` file in the same directory as the `infoFile`. These contain model parameters and should not be deleted!

## Step 10: Running/Testing a model

`re = testCnnStack(infoFile, testFile);`

This uses the model information in `infoFile` (created in training the model) in order to run the model on the specified `testFile` (created with `exportImageStackFeatures`). The result is a file, whose name ends with `_cnnClass.mat`. This is analogous to the `_dnnClass.mat` files produced by the DNN models, and can be used in the same ways for sorting and ROC curve creation.
