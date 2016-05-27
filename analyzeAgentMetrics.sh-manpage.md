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

analyzeAgentMetrics.sh - Generate rankings summary for agent side metrics

<a id="synopsis"></a>

# SYNOPSIS

analyzeAgentMetrics.sh [-ahou] [-f file] metricsFile

<a id="description"></a>

# DESCRIPTION

analyzeAgentMetrics.sh provides a summary ranking of agent side metrics based on values provided in Eric Melski's blogs about agent metrics. See [Resources](Resources) topic for links to the blogs.

<a id="options"></a>

# OPTIONS

**-a**
: Specify all analysis options (same as -bou).

**-b**
: Bandwidth performance analysis (with -f, compare values against second file).

**-d**
: Side by side diff (must also specify -f).

**-f &lt;file&gt;**
: Specify second file for two agent metrics summary file analysis.

**-o**
: Overall time usage performance analysis (with -f, compare values against second file).

**-u**
: Usage record performance analysis (with -f, compare values against second file).

<a id="examples"></a>

# EXAMPLES

Generate all rankings for agent side metrics summary file:

`./analyzeAgentMetrics.sh -a build35.agentsum`

Generate side by side diff of two metrics files:

`./analyzeAgentMetrics.sh -df build36.agentsum build35.agentsum`

<a id="author"></a>

# AUTHOR

analyzeAgentMetrics.sh was written by Ken McKnight &lt;kmcknight (at sign) electric-cloud.com&gt;

<a id="copyright-notice"></a>

# COPYRIGHT NOTICE

Copyright (c) 2016 Ken McKnight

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