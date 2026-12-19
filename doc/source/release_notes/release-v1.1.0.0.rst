.. _release-v1.1.0.0:

==================
:release:`1.1.0.0`
==================

* ``docs``: added jupyter notebook with download and plot
* ``docs``: add binder links and required files
* ``docs``: added function docstrings
* ``feat``: added ``utility`` module for file and download management
* ``fix``: include data directory in setup install
* ``feat``: added list function for finding files on the GFZ ICGEM
* ``docs``: add widget for selecting model to jupyter notebook
* ``docs``: initial documentation :pull:`1`
* ``ci``: add initial workflow for checking syntax :pull:`1`
* ``docs``: update readme to add badges and license information :pull:`1`
* ``feat``: add gravity anomaly and disturbance routines :pull:`2`
* ``docs``: use ``sphinx_rtd_theme`` for documentation
* ``docs``: change some markdown docs to rst
* ``refactor``: rename gravity model reader
* ``docs``: add contribution guidelines :pull:`3`
* ``ci``: don't run python 3.5 in tests :pull:`3`
* ``docs``: more documentation standardization :pull:`3`
* ``docs``: update docs and README :pull:`4`
* ``docs``: add citations to documentation :pull:`5`
* ``docs``: use rst for all docs :pull:`5`
* ``docs``: note that Geodetic Reference System 1967 is IAU ellipsoid :pull:`5`
* ``docs``: add semantic commit message documentation
* ``ci``: pin ``proj`` to v7 for ``cartopy`` install
* ``ci``: homebrew now installs ``proj8`` by default
* ``ci``: ``proj8`` deprecated and removed the ``proj_api.h`` header
* ``feat``: add spatial module for ellipsoidal operations :pull:`7`
* ``feat``: can change to and from different tide systems (not just from tide free) :pull:`7`
* ``docs``: update documentation :pull:`7`
* ``feat``: output spherical harmonic degree and order in dict :pull:`7`
* ``fix``: adjustable minimum option in gaussian weights :pull:`8`
* ``ci``: install proj from source for cartopy deps :pull:`8`
* ``refactor``: using python logging for handling verbose output :pull:`9`
* ``feat``: add version program and add package __version__ attribute :pull:`9`
* ``feat``: add geoid calculator for input files :pull:`10`
* ``ci``: add gdal and hdf5 :pull:`10`
* ``ci``: install flake8 and pytest from requirements-dev :pull:`10`
* ``docs``: pin docutils to 0.18
* ``feat``: add function for attempting to extract projection :pull:`11`
