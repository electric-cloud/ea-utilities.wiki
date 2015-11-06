# Overview
Welcome to the eawrapper wiki! eawrapper provides a wrapper script to ElectricAccelerator emake with common flags and methods to manage history/annotation files.

# Files
This project contains the following files:
* makefiles
  * jobcache.mk - simple makefile to verify Jobcache is working properly
    * Example: `./eawrapper.sh -- -f jobcache.mk`
  * verify.mk - simple makefile to verify ElectricAccelerator environment is working properly
    *    Example: `./eawrapper.sh -- -f verify.mk`
* scripts
  * agentMetrics.sh - generate agent side metrics summary file for specified build ID
    * Example: `./agentMetrics.sh 1234`
  * annodiff.tcl - diffs two annotation files and provides timing deltas
    * Example: `./annodiff.tcl -format short -comparison better -delta 215 build_40.anno build_51.anno`
  * annooverlay.tcl - overlay up to 4 annotation files to visualize cluster usage in ElectricInsight
    * Example: `./annooverlay.tcl -annofile overlay_build123.anno build1.anno build2.anno build3.anno`
  * eawrapper.sh - wrapper script

# Contact Authors
_**Wrapper script**_
* Ken McKnight ([kmcknight@electric-cloud.com](mailto:kmcknight@electric-cloud.com))

_**Jobcache Verification**_
* Alan Post ([apost@electric-cloud.com](mailto:apost@electric-cloud.com"))

# ElectricAccelerator Resources

## Online Help
* http://docs.electric-cloud.com/accelerator_doc/AcceleratorIndex.html

## Knowledge Base Articles
* [Error Codes](https://helpcenter.electric-cloud.com/hc/en-us/articles/202830213-Accelerator-Error-Codes-and-remedial-actions-)

## Electric Cloud Blog
* [ElectricAccelerator Agent Metrics, part 1](http://electric-cloud.com/blog/2008/10/digging-into-accelerator-agent-metrics-part-1/)
* [ElectricAccelerator Agent Metrics, part 2](http://electric-cloud.com/blog/2008/11/electricaccelerator-agent-metrics-part-2/)

## Eric Melski's Blog
* [Exceptions to conflict detection in ElectricMake](http://blog.melski.net/2011/10/11/exceptions-to-conflict-detection-in-electricmake/)
* [ElectricAccelerator Job Compendium](http://blog.melski.net/2011/08/29/electricaccelerator-job-compendium/)
* [ElectricMake debug log levels](http://blog.melski.net/2012/01/09/electricmake-debug-log-levels/)