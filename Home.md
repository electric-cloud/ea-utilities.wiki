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
  * [agentMetrics.sh](agentMetrics.sh-manpage) - generate agent side metrics summary file for specified build ID
  * [annodiff.tcl](annodiff.tcl-manpage) - diffs two annotation files and provides timing deltas
  * [annooverlay.tcl](annooverlay.tcl-manpage) - overlay annotation files to visualize cluster utilization in ElectricInsight
  * [eawrapper.sh](eawrapper.sh-manpage) - `emake` wrapper script

# Contact Authors
_**Scripts**_
* Ken McKnight ([kmcknight@electric-cloud.com](mailto:kmcknight@electric-cloud.com))

_**Jobcache Verification**_
* Alan Post ([apost@electric-cloud.com](mailto:apost@electric-cloud.com"))

# ElectricAccelerator Resources

## Online Help
* [Home Page](http://docs.electric-cloud.com)
* http://docs.electric-cloud.com/accelerator_doc/AcceleratorIndex.html

## Knowledge Base Articles
* [Home Page](https://helpcenter.electric-cloud.com/hc/en-us/sections/200516893-Accelerator-KB)
* [Error Codes](https://helpcenter.electric-cloud.com/hc/en-us/articles/202830213-Accelerator-Error-Codes-and-remedial-actions-)

## Electric Cloud Blog
* [Home Page](http://electric-cloud.com/blog)
* [ElectricAccelerator Agent Metrics, part 1](http://electric-cloud.com/blog/2008/10/digging-into-accelerator-agent-metrics-part-1/)
* [ElectricAccelerator Agent Metrics, part 2](http://electric-cloud.com/blog/2008/11/electricaccelerator-agent-metrics-part-2/)

## Eric Melski's Blog
* [Home Page](http://blog.melski.net)
* [Exceptions to conflict detection in ElectricMake](http://blog.melski.net/2011/10/11/exceptions-to-conflict-detection-in-electricmake/)
* [ElectricAccelerator Job Compendium](http://blog.melski.net/2011/08/29/electricaccelerator-job-compendium/)
* [ElectricMake debug log levels](http://blog.melski.net/2012/01/09/electricmake-debug-log-levels/)