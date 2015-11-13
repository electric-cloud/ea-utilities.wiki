# Table of Contents

* [NAME](#name)

* [SYNOPSIS](#synopsis)

* [DESCRIPTION](#description)

* [OPTIONS](#options)

* [EXAMPLES](#examples)

* [AUTHOR](#author)

* [COPYRIGHT NOTICE](#copyright-notice)

<a id="name"></a>

# NAME

eawrapper.sh - Provides a starting point for wrapping ElectricAccelerator emake with the necessary options to perform a customer build

<a id="synopsis"></a>

# SYNOPSIS

eawrapper.sh [-a file] [-b file] [-hr] [-- gmake/emake options] [target ...]

<a id="description"></a>

# DESCRIPTION

eawrapper.sh is intended to provide a starting point for wrapping
ElectricAccelerator emake with the necessary options to perform a customer
build. A minimum of three shell variables must be set in the script to configure
it properly for the user's ElectricAccelerator environment:

* cmHost - Cluster Manager host name
* projectName - Project name
* emakeOutputDir - Directory to hold `emake` output files

All emake-specific options should be added by this script, so you need only
specify your normal make options and command-line arguments.

Note: Not all options of emake are specified in this template. For a complete
list, see the online documentation at [http://docs.electric-cloud.com](http://docs.electric-cloud.com), or use
`emake --help`.

<a id="options"></a>

# OPTIONS

**-a &lt;file&gt;**
: Post-build hook.

**-b &lt;file&gt;**
: Pre-build hook.

**-r**
: Reset history (aka no-history build - history file backed up).

<a id="examples"></a>

# EXAMPLES

Run the 'all' target using `emake`:

`./eawrapper.sh all`

Run the 'all' target using `emake`, specifying a makefile flag `-f verify.mk` and an additional `emake` option `--emake-maxagents=20`:

`./eawrapper.sh -- --emake-maxagents=20 -f verify.mk all`

Run the 'all' target using `emake`, but first run a pre-build script:

`./eawrapper.sh -b prebuild.sh all`

<a id="author"></a>

# AUTHOR

eawrapper.sh was written by Ken McKnight &lt;kmcknight (at sign) electric-cloud.com&gt;

<a id="copyright-notice"></a>

# COPYRIGHT NOTICE

Copyright (c) 2015 Ken McKnight

All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice,
  this list of conditions and the following disclaimer.
* Redistributions in binary form must reproduce the above copyright
  notice, this list of conditions and the following disclaimer in the
  documentation and/or other materials provided with the distribution.
* Neither the name of Electric Cloud nor the names of its employees may
  be used to endorse or promote products derived from this software
  without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.