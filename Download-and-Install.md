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

### Downloading the tutorial data and other .mat files

When you download the toolbox via the link above, any file that is saved as a .mat file (including the example data) will not download. This is an issue due to file size - the example data are too large to store locally and are instead stored via [GitHub Large File Storage](https://git-lfs.github.com). While files with the correct names are included in the folder, what is downloaded is a ~130 bytes pointer used by GitHub Large File Storage to link to the full data set, e.g. toolbox-master/examples/example1_EEGcanonicalmaps/example1_data.mat is 133 bytes when downloaded via the link above, while the real data set should be 20 MB. 

This means you will receive errors such as the following any time you try to load a .mat file: 

```Error using load
Unable to read MAT-file
PATH/MATFILE.mat.
Not a binary MAT-file. Try load -ASCII to read as text
```

We are currently working on an automated solution to this and hope to get it rolled out ASAP. For now, any time you receive this error, you can manually visit [the GitHub repository](https://github.com/plus-microstate/toolbox), navigate to the file, and click Download. Then replace the file giving errors with the downloaded file, and (hopefully!) this should work. If this solution does not work for you, there is currently an open discussion on this problem on the [Issues Page](https://github.com/plus-microstate/toolbox/issues/2) so it would be appreciated if you let us know there or via [email](mailto:L.Tait@bham.ac.uk).
