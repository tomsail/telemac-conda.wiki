Welcome to the wiki of the conda package of the openTELEMAC system!

![TELEMAC](http://www.opentelemac.org/media/kunena/attachments/75/openTELEMAC_hr.png)

This package is free and open-source.

First have a look on how to [install conda](https://github.com/tomsail/telemac-conda/wiki/Install-conda).

# Why conda? 

The primary value of Conda is:
* It is multi-platform, running on Windows, Mac and Linux,
* It is multi-language, supporting Python, R, Ruby, Lua, Scala, Java, JavaScript, C/ C++, FORTRAN, and more, and
* It has a very efficient and advanced [mechanism for managing dependencies across platforms](https://en.wikipedia.org/wiki/Conda_(package_manager)).

# TELEMAC

The package was build using this guide on [Medium](https://medium.com/runic-software/simple-guide-to-conda-packages-4658cee798d6)

The first release is build for a minimal setup: 
* all the TELEMAC-MASCARET modules: 
  * ARTEMIS
  * COURLIS
  * GAIA
  * KHIONE
  * NESTOR
  * POSTEL3D
  * SISYPHE (removed)
  * STBTEL
  * **API**
  * TELEMAC2D
  * TELEMAC3D
  * TOMAWAC
  * WAQTEL
(see the manuals for all modules here on [opentelemac.org](http://wiki.opentelemac.org/doku.php?id=documentation_v8p4r0#user_manuals))

* all the basics compilers and tools: 
  * gfortran
  * openmpi
  * python (3.10)

* compiled dynamically: working (API operational)

More info about running TELEMAC using the conda package is on the [wiki](https://github.com/tomsail/telemac-conda/wiki/Running-TELEMAC)
 
