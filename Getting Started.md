*cptk* is a command-line-interface designed by and for competitive programmers.
It is written in pure Python, and is very intuitive and customizable.
In just a few minutes, your *cptk* project will be configured and ready to use!


## Install cptk

*cptk* is implemented for and tested with **CPython>=3.7**.
To install *cptk*, simply use `pip`:

<details open><summary>Windows</summary>
<pre>$ py -m pip install cptk</pre></details>

<details open><summary>Linux / MacOS</summary>
<pre>$ python3 -m pip install cptk</pre></details>

After the installation, you can assert that *cptk* is accessible in your terminal:

```shell
$ cptk --version
cptk v1.2.3
```

> Note: You may need to open a new terminal session for the change to take effect.
> In some cases, a full reboot may be required.


## Initialize a cptk project

A *cptk* project is defined using a single configuration file named
`project.cptk.yaml`. This file should be placed in the root directory of your
project, and its presence indicates to *cptk* that all of the subdirectories
of the folder that the file is located in are a part of the project.

The `project.cptk.yaml` has a ton of required and optional fields that can be
customized to give the end user the best experience possible.
We will some of the useful and common once here, however all of those fields
and options are covered fully in the [Project Configuration] page.

[Project Configuration]: https://github.com/RealA10N/cptk/wiki/Project-Configuration

### The initialize subcommand

To initialize a new cptk project in the current working directory,
use the `cptk init [template]` subcommand.
Currently, we provide two basic templates that you can chose from:

<details open><summary>For C++ developers</summary>
<pre>$ cptk init g++</pre></details>

<details open><summary>For Python developers</summary>
<pre>$ cptk init py</pre></details>

After running the command, *cptk* will construct a basic `project.cptk.yaml`
file for you, and a new `.cptk` directory will be created.
