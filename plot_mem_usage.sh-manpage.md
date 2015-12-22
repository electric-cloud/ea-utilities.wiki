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

plot_mem_usage.sh - Create png of memory usage from --emake-debug=m via gnuplot 

<a id="synopsis"></a>

# SYNOPSIS

plot_mem_usage.sh debugLog

<a id="description"></a>

# DESCRIPTION

plot_mem_usage.sh creates a png of memory usage from --emake-debug=m via gnuplot.

<a id="options"></a>

# OPTIONS

none

<a id="examples"></a>

# EXAMPLES

Generate a memory usage png for debug log emake.dlog:

`./plot_mem_usage.sh emake.dlog`

<a id="author"></a>

# AUTHOR

plot_mem_usage.sh was written by Ken McKnight &lt;kmcknight (at sign) electric-cloud.com&gt;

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