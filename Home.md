h1. LEAP

The Latency-insensitive Environment for Application Programming (LEAP) is a set of modules that provide a convenient platform for the development of FPGA-based applications.  To get started with LEAP, you need AWB. Documentation and *installation instructions* are [[here|https://github.com/AWB-Tools/awb/wiki//]]. The examples on that page are all LEAP based designs. If you are feeling lazy, VirtualBox images can be downloaded [[here|VirtualBoxImages]].

h2. Releases

The latest LEAP release is version [[15.02|LEAP-Release-v15.02]]. Debian packages are available for Ubuntu 14.04 "Trusty" and 12.04 "Precise".

h2. License

LEAP is released under BSD and MIT license terms.

h2. Publications

LEAP [[papers|Papers]] and [[talks|Talks]].

h2. Sources

LEAP sources are organized in a hierarchy of repositories:
* [[LEAP-Core|https://github.com/LEAP-Core]] contains the central libraries that manage compilation, I/O and memory.
* [[LEAP-Workloads|https://github.com/LEAP-Workloads]] holds sample applications written in the LEAP framework.

Compilation of LEAP is also dependent on code from a few other libraries:
* [[AWB - the Architect's Workbench|https://github.com/AWB-Tools/awb/wiki]] for composing LEAP modules into systems.
* [[asimcore|https://github.com/Asim-Modeling/asimcore]] contains some required header files.

h2. LEAP facilities

One of the chief difficulties in developing for FPGAs is interfacing with the physical devices attached to the FPGA.  LEAP abstracts the physical devices using a set of simple abstraction layers.  Additionally LEAP provides a library of generally useful services built on top of these abstraction layers. LEAP facilities include:

h3. [[Communication Services]]
* [[SoftConnections|soft_connections]] modular interconnect, supporting latency-insensitive channel-based communications among multiple heterogeneous platforms
* [[RRR]]-based remote request response protocol


h3. [[Memory services]]
* [[LEAP Scratchpads|Scratchpads]], an abstract interface to memory
* [[Coherent Scratchpads|Coherent Scratchpads]], extending LEAP scratchpads to support shared memory in FPGA

h3. [[Service Libraries]]

LEAP provides multiple service libraries built on top of its communications services. Some include: 

* [[STDIO]]
* [[Dynamic parameters]]
* [[Debugging support]]

LEAP layers on top of various physical platforms by replying on a standard low-level interface provided by various physical board-specific [[platforms|Platforms]].

h2. Configuration

As with all AWB-based projects the build process for a LEAP design involves a configuration step where a sub-set of .awb modules from the module pool are collected into a build tree where Make (or SCons) can be invoked. A description of this process and the facilities provided is [[here|configuration]], including a description of the modular [[Build Pipeline]]. LEAP also supports a simple FPGA programming and management tool, [[leap-fpga-ctrl]].

h2. Platform Support

LEAP supports a number of commercially available platforms including:

h3. Xilinx-based platforms
* [[Xilinx XUPV5|https://github.com/AWB-Tools/awb/wiki/XUPV5]]
* [[Xilinx ML605|ML605-and-VC707]]
* [[Xilinx VC707|ML605-and-VC707]]

h3. Altera-based platforms

* [[Generic Altera]]

[[Multiple FPGA|MultiFPGA]] configurations of these systems are also supported.

h2. Running a LEAP Program

A basic tutorial for running a LEAP program can be found [[here|LEAP Tutorial]].

h2. Bluespec

LEAP is written in Bluespec System Verilog.  Applications written in Bluespec can take advantage of all LEAP features.  Applications written in any synthesizable language can connect to LEAP services through shims.

* [Bluespec documentation](http://wiki.bluespec.com/Home/BSV-Documentation)
* [Getting started](http://wiki.bluespec.com/Home/Getting-Started)
* Very brief [Bluespec introduction](http://asim.csail.mit.edu/redmine/attachments/download/152/201403_Bluespec_Bare_Minimum.pptx) for LEAP users

h2. Tutorials

* We will be presenting a [[LEAP tutorial|Tutorial-FPL2015]] focused on HLS at [FPL 2015](http://www.fpl2015.org/) in London.
* [[LEAP tutorial|Tutorial-FPL2014]] at [FPL 2014](http://www.fpl2014.org/) in Munich.