To facilitate development, Flory classes are split up into different files to combine them along with external libraries, utils/build.py is used to build the files. 

Build.py usage 
====
By default, the build.py concatenates all the source files and then minifies them using [Google's Closure Compiler](https://github.com/google/closure-compiler). You can additionally specify to build the demos or to avoid minifying.

`build.py [options]`

Options:
 
 - `-h, --help`       show this help message and exit
 - `-m, --minify`     minify the output.
 - `-d, --demo`      build the demos.
 - `-n, --no_source`  do not build the base source file.