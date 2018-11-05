Lots of useful information can be found in the [README](https://github.com/hcsullivan12/sipmWheel/blob/master/README.md) file associated with this code.

What is contained here is meant to be an easy to follow set of instructions to make sure installation and running goes relatively painless

# **Installation**

You will need to have ROOT installed and loaded such that the CMAKE files know about the ROOT dependencies. I've verified that this works with ROOT v6.12/06. You can find this version to install either from source or for  [specific distributions here](https://root.cern.ch/content/release-61206)

If you encounter the need for additional dependencies, the code should throw an error guiding you to the package you need.

Now you can clone the repository with the commands

`cd /whatever/directory/you/want/to/install`

`git clone https://github.com/hcsullivan12/sipmWheel.git`

`cd sipmWheel`

`mkdir build`

`cd build`

`cmake ..`

`make`

# **Structuring you data folders**
You will point your configuration files to where your data resides. Right now, the waveform analysis is based on waveform text files written from a Teledyne Lecroy oscilloscope. Each data run is expected to have "N" SiPM's taking data simultaneously (where "N" is some even number of SiPM's)

Within each SiPM folder is expected to be a bias voltage folder which matches the biases you list in your configuration file (under "nBiases" and "biases")

Hopefully the image below helps you see the data structure
![SiPMWheel Data Structure](https://github.com/hcsullivan12/sipmWheel/blob/master/notes/siPMWheelData.png)

# **Running over some example data**