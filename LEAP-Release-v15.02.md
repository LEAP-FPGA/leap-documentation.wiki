LEAP v15.02 was released on February 27, 2015. 

# Features

* Full support for Xilinx Vivado builds
* Improved support for Synplify -- Xilinx device drivers may now be compiled using Synplify
* Support for light-weight clock dividers
* Partial support for the automatic inference of area groups and design partitions
* Upgraded Xilinx memory controller
* Numerous bug fixes

# Release Branches 
The following core packages are included in this release:

* [leap](https://github.com/LEAP-Core/leap/tree/v15.02) - core LEAP libraries and build system.
* [leap-platforms](https://github.com/LEAP-Core/leap-platforms/tree/v15.02) - board support libraries.
* [leap-multifpga](https://github.com/LEAP-Core/leap/tree/v15.02) - support for heterogeneous and multiple-FPGA systems.

# Virtual Machine

Kick the tires with a [[virtual machine|VirtualBoxImages]]

# Installation on Ubuntu 14.04

Debian packages are provided as a convenience.  

Add the file /etc/apt/sources.list.d/asim.list with the following content:

<pre>
## LEAP Repository

deb http://asim.csail.mit.edu/apt/releases/ubuntu trusty main
deb-src http://asim.csail.mit.edu/apt/releases/ubuntu trusty main

</pre>

Next, update your repository information:

<pre>
apt-get update
</pre>

And finally, install LEAP: 

<pre>
apt-get install leap leap-platforms leap-multifpga
</pre>

# Installation on Ubuntu 12.04

Although we recommend new installations use Ubuntu 14.04, we have also provided v15.02 packages for 12.04.  If you already have an AWB installation, apt-get upgrade should pick up the new version.   

Add the file /etc/apt/sources.list.d/asim.list with the following content:

<pre>
## LEAP Repository

deb http://asim.csail.mit.edu/apt/releases/ubuntu precise main
deb-src http://asim.csail.mit.edu/apt/releases/ubuntu precise main

</pre>

Next, update your repository information:

<pre>
apt-get update
</pre>

And finally, install LEAP: 

<pre>
apt-get install leap leap-platforms leap-multifpga
</pre>
