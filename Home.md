# Overview
Welcome to the ea-utilities wiki! ea-utilities provides utilities for ElectricAccelerator, including a wrapper to emake with common flags and methods to manage history/annotation files. There are also several other utilities based on the ElectricAccelerator platform.

# Files
This project contains the following files:
* makefiles
  * jobcache.mk - simple makefile to verify Jobcache is working properly
    * Example: `./eawrapper.sh -- -f jobcache.mk`
  * verify.mk - simple makefile to verify ElectricAccelerator environment is working properly
    *    Example: `./eawrapper.sh -- -f verify.mk`
* scripts
  * [agentMetrics.sh](agentMetrics.sh-manpage) - generate agent side metrics summary file for specified build ID
  * [annodiff.tcl](annodiff.tcl-manpage) - diffs two annotation files and provides timing deltas ([Screenshot1](https://github.com/electric-cloud/eawrapper/raw/master/images/annodiff_short_example.png)|[Screenshot2](https://github.com/electric-cloud/eawrapper/raw/master/images/annodiff_long_example.png))
  * [annooverlay.tcl](annooverlay.tcl-manpage) - overlay annotation files to visualize cluster utilization in ElectricInsight ([Screenshot](https://github.com/electric-cloud/eawrapper/raw/master/images/annooverlay_example.png))
  * [eawrapper.sh](eawrapper.sh-manpage) - `emake` wrapper script
  * [plot_mem_usage.sh](plot_mem_usage.sh-manpage) - plot memory usage of `emake` from data produced by `--emake-debug=m` option ([Screenshot](https://github.com/electric-cloud/eawrapper/raw/master/images/plot_mem_usage_example.png))

# Resources

There are many resources available for ElectricAccelerator. See the [Resources](Resources) page for more details.

# Contact Authors
_**Scripts**_
* Ken McKnight ([kmcknight@electric-cloud.com](mailto:kmcknight@electric-cloud.com))

_**Jobcache Verification**_
* Alan Post ([apost@electric-cloud.com](mailto:apost@electric-cloud.com"))