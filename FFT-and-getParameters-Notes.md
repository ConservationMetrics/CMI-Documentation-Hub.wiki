These are notes from a meeting with David Klein on 6/15/2017 about how getParameters works and how to set them based on sample rate and signal. 


## Some Basics on FFTs
From https://www.rationalacoustics.com/files/FFT_Fundamentals.pdf

"An FFT (Fast Fourier Transform) is a mathematical method for moving signals between the time and frequency domains. 
It is transforming data from the time domain into the frequency domain, where information exists about the spectral content of signals. The Fourier Transform allows us to convert a time signal to the complex frequency domain, meaning the spectral data contains information about both the amplitude and phase of the sinusoidal components that make up the signal. Resolution is inversely related between the time and frequency domains. Using longer FFT sizes provides higher resolution spectral data but more “sluggish” time response, while shorter FFT sizes provide lower spectral resolution but faster time response."

From the document https://cas.web.cern.ch/cas/Denmark-2010/Caspers/Tektronix%20%20primer%20on%20overlapping%20FFT%20signals%202009%20CAS2010.pdf

"The mathematics of an FFT requires that the number of samples used must be an exact power of 2. Also, the FFT requires that the number of time samples in the input frame must be the same as the number of frequency samples, or bins, that will be contained in the spectrum output from the FFT. A very common frame length is 1024 points.

The visibility of events occurring faster than a frame length in time can be greatly enhanced by overlapping multiple Time to-Frequency transforms. The same string of digital samples of the incoming analog signal is used, but instead of simply chopping it into sequential frames, the incoming samples can be placed into frames such that, for example, the samples starting with number 1 to 1024 are placed into frame one, then samples 512 to 1536 are placed into frame two, samples 1025 to 2048 are placed into frame three, and so on. In this manner each frame has 1024 sequential samples, but the first half of them are shared with the previous frame, and the last half are shared with the subsequent frame"

It is very common to have overlap when computing spectrograms. The above example is for 50% overlap, but at times its useful to use more overlap.  When overlapping bins, there will be a certain amount of file that is considered non-overlap. For example, if you have 512 bins overlapped 75% there will be 25% that is non-overlap, so 128 samples.   If you overlapped 512 bins 87.5% you would have 12.5% non-overlap, corresponding to 64 bins.  

# Auditor 

## What if there are files in one stream that have 2 different sample rates?
Basically when making a fig auditor is able to extract the sample rate from all files in that stream.  It then uses the lowest sample rate in the stream as the maximum sample rate in the fig. This makes sure its not computing metrics in a sample rate that doesn't exist in the low frequency data. This is the Fs value in getParameters and does not need to be set. It happens automatically during fig creation.

## Adjusting the specRes_Hz in getParameters
The specRes_Hz represents the spectral resolution of the fig in Hertz. This is essentially the number of hertz per bin in the fig. For example a file with 22050Hz sample rate data with 512 bins will have 43Hz per bin. A 22050Hz sample rate file with 2048 bins will have only 10.7Hz per bin.  This creates more spectral resolution.  As a standard, we generally use 512 bins but this can be tailored for the signal of interested.   For example for the elephant data, a file with 2000Hz sample rate with 512 bins will have only 3.9 Hz per bin, but if that does not provide enough spectral resolution for the signal to be clear (for both a person and the model) a resolution of 1Hz per bin or even 0.5Hz per bin would be possible.  

## Adjusting tempRes_ms in getParameters
The tempRes_ms represents the temporal resolution of the fig in miliseconds. This is essentially the number of ms in each bin.  As a general rule, a higher spectral resolution will require a longer temporal resolution and visa versa.  This is related to the amount of overlap in the spectrogram.   


For example our normal 22050kHz data with 512 bins has 87.5 overlap which corresponds to 12.5% non-overlap and 64 bins non-overlap resulting in a temporal resolution of 2.9ms (64/22050=.0029sX1000=2.9ms).  This is general way to convert your time resolution.  If instead you used 1024 bins, you would have 128 non-overlap bins corresponding to 5.8ms per bin.  

## Choosing parameters per species

For high frequency signals with short time duration (bats) you would want a high temporal resolution and a low frequency resolution

For low frequency signals with long time duration (elephants, blue whales) you would want a high frequency resolution and a low temporal resolution. 

You should look at your signal of interest before creating figs.  If you open audacity and adjust your FFT size until the signal looks good, you can then back calculate what your resolutions should be. It will be good practice in the future to **NOTE** the getParameters settings that were used to create figs! 

# DNN vs CNN and temporal resolution







