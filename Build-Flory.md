Flory is split up into different files each containing it's own class. In order to combine them together to create a final file, utils/build.py is used to build the files. Building Flory yourself is useful if you are going to be developing for Flory. 

#Build.py usage


By default, the build.py concatenates all the source files and then minifies them using [Google's Closure Compiler](https://github.com/google/closure-compiler). You can additionally specify to build the demos or to avoid minifying.



```
build.py [options]

Options:
  -h, --help       show this help message and exit
  -m, --minify     minify the output.
  -d, --demo       build the demos.
  -n, --no_source  do not build the base source file.
  -q, --quiet      produces no output except for success or fail message.
  -v, --verbose    produces more output information.
```
##Choosing sources to include
build.py makes use of JSON files to indicate the sources file locations and the order of their include.

### Flory.js source
The files that are included in the base source build are stored in a JSON array in `utils/build/source_order.cfg`. Simply add a path relative to the Flory root folder to include it in the source build. However, keep in mind that the order of the paths are important as they directly map to the order in which the files will be concatenated.

### Demos
Similarly, the demos are built according to the JSON stored in `utils/demo_info.cfg`.

```JSON
{
	"name" : "lennardJones",
	"scripts" : [
			"build/flory.js",
			"demo/lennardJones/lennardJones.js"
	]
}
```
Each `demo` object must contain a `name` key identifying the demo. The `scripts` key must be an array of string paths that give the order of inclusion of the source files.