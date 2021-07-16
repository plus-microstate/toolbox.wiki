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

The first time you run the toolbox, you need to install some additional files. This is done by typing
```
microstate.functions.install
```
This does not need to be run every time you use +microstate, but it is worth running occasionally since the command will additionally update the toolbox to the latest version if an older version is installed. 

If you have already worked through the tutorials, it is much faster to call `microstate.functions.install('-data')`, which will not download the example data. You can always call `microstate.functions.install` with no inputs if you want to install the example data at a later date. 
