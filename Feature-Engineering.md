There were three main families of features used.

**Family 1 - Fast Fourier transform (FFT) Family**  
_[Link to R code](https://github.com/JovanSardinha/Project_Adleman/blob/master/feature_extraction/FFT.R)_  
This family containts  
 - 100 features per file which represent each file in the real domain after a specific FFT transformation.
 - 100 features per file which represent each file in the imaginary domain after a specific FFT transformation.

**Family 2 - File Size Analysis Family**  
_[Link to R code](https://github.com/JovanSardinha/Project_Adleman/blob/master/feature_extraction/fileSize.R)_  
This family contains attributes that were dereived from the file size data. 

**Family 3 - Segment Analysis Family**  
_[Link to R code](https://github.com/JovanSardinha/Project_Adleman/blob/master/feature_extraction/segmentAnalysis.R)_  
This family contains attributes that were derived from the metadata and headers. There are about 10 features per file in this family. 