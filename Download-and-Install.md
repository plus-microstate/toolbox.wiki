### Download

The easiest way to download the toolbox is to click the following link: 

[**Download +microstate**](https://github.com/plus-microstate/toolbox/archive/refs/heads/master.zip)

Alternatively, the toolbox can be downloaded from [the toolbox GitHub repository](https://github.com/plus-microstate/toolbox). 

### Dependencies

MATLAB must be installed to run +microstate, which has been tested on MATLAB R2017b and higher. Additionally, the following MATLAB toolboxes are required: [Statistics and Machine Learning](https://www.mathworks.com/products/statistics.html), [Signal Processing](https://www.mathworks.com/products/signal.html), and [Wavelet](https://www.mathworks.com/products/wavelet.html). 

### Installation

To install the toolbox, unzip the downloaded folder (toolbox-master), then open MATLAB and enter 
```markdown
addpath('PATH/toolbox-master')
```
in the MATLAB console (here `PATH` is the location in which you saved the toolbox-master directory, usually `~/Downloads`). You must either do this each time you open MATLAB, or to permenantly add +microstate to the path you can add toolbox-master to the path using MATLAB's `pathtool` function. 

You can check that the toolbox is properly installed by typing 
```markdown
microstate.functions.toolbox_path
```
in the MATLAB console. If installed correctly, this command returns a string containing the directory with the +microstate toolbox. Otherwise, you will receive an error.

### Downloading the tutorial data

When you download the toolbox via the link above, the example data will not download. This is an issue due to file size - the example data are too large to store locally and are instead stored via [GitHub Large File Storage](https://git-lfs.github.com). While files with the correct names are included in the folder, what is downloaded is a ~130 bytes pointer used by GitHub Large File Storage to link to the full data set, e.g. toolbox-master/examples/example1_EEGcanonicalmaps/example1_data.mat is 133 bytes when downloaded via the link above, while the real data set should be 20 MB. 

To download the full data and run the tutorials, you must manually download the example data and place the data in the correct folders. Instructions are given below:

**Example 1**: Download the example 1 data by clicking this link: [**example1_data.mat**](https://github.com/plus-microstate/toolbox/raw/master/examples/example1_EEGcanonicalmaps/example1_data.mat). If the link has worked correctly, you should have downloaded a 20.4 MB file called "example1_data.mat" in your Downloads folder. Move this to the folder toolbox-master/examples/example1_EEGcanonicalmaps/example1_data.mat, overwriting/replacing the 133 bytes version of this file already in this directory. 

**Example 2**: Download the example 2 data by clicking this link: [**example2_data.mat**](https://github.com/plus-microstate/toolbox/raw/master/examples/example2_MEGtopographicERP/example2_data.mat). If the link has worked correctly, you should have downloaded a 186.9 MB file called "example2_data.mat" in your Downloads folder. Move this to the folder toolbox-master/examples/example2_MEGtopographicERP/example2_data.mat, overwriting/replacing the 134 bytes version of this file already in this directory. 

**Example 3**: This example entirely uses simulated data sets, so nothing needs to be done. 

**Example 4**: Download the example 4 data by clicking this link: [**example4_data.mat**](https://github.com/plus-microstate/toolbox/raw/master/examples/example2_MEGtopographicERP/example2_data.mat). If the link has worked correctly, you should have downloaded a 186.9 MB file called "example2_data.mat" in your Downloads folder. Move this to the folder toolbox-master/examples/example2_MEGtopographicERP/example2_data.mat, overwriting/replacing the 134 bytes version of this file already in this directory. 