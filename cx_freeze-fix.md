To compile or "freeze" the python script down to an .exe that can run on a computer without python installed, you should run `python setup.py build` (after using the tool at least once to set it up properly). You'll get a build folder that contains an exe that is then portable.

Find the hooks.py file in cx_freeze folder. Change line 548 from finder.IncludePackage("scipy.lib") to finder.IncludePackage("scipy._lib").

