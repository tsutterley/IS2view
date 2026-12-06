##################
`Release v0.0.1`__
##################

* ``fix``: pin ``s3fs`` to prevent ``boto3`` incompatibility issue
* ``refactor``: using ``pathlib`` to define and expand paths :pull:`23`
* ``feat``: add functions to retrieve and revoke NASA Earthdata User tokens :pull:`23`
* ``fix``: add from future annotations to ``utilities`` :pull:`23`
* ``refactor``: update ``postBuild`` with release of ``ipyleatlas-s3aflet`` :pull:`23`
* ``fix``: update ``postBuild`` for ``yarn`` error `yarnpkg/berry#4570 <https://github.com/yarnpkg/berry/issues/4570>`_ :pull:`22`
* ``fix``: set import ``warnings`` to ``"module"`` :pull:`21`
* ``feat``: add functions for managing and maintaining ``git`` repositories :pull:`20`
* ``feat``: added case for warping input image :pull:`19`
* ``fix``: add ``zarr`` to dependencies
* ``docs``: add recipe for setting AWS credentials
* ``docs``: slimmer build to prevent overutilization :pull:`18`
* ``docs``: add data citations :pull:`18`
* ``refactor``: new s3 path for ``atlas-s3`` asset :pull:`18`
* ``feat``: add ``io`` module for reading from ``zarr`` files :pull:`17`
* ``docs``: update Getting Started with R002 links
* ``docs``: update Resources with R002 links
* ``docs``: add data product tables
* ``docs``: slimmer builds to prevent RTD overutilization
* ``refactor``: update ``postBuild`` for ``ipyleaflet`` clone
* ``fix``: ``postBuild`` to add ``webpack yarn install`` :pull:`16`
* ``feat``: public release of NSIDC s3 access :pull:`16`
* ``docs``: add getting started guide :pull:`15`
* ``fix``: add get ``crs`` function to ``leaflet``
* ``feat``: add query granules for local and s3 :pull:`14`
* ``docs``: update average plot recipe for all regions :pull:`13`
* ``docs``: add attributes and parameters for classes :pull:`12`
* ``feat``: add function for DEM image service layers :pull:`11`
* ``refactor``: ice_area for R002 :pull:`2`
* ``docs``: add some documented recipes :pull:`10`
* ``refactor``: save entire geojson feature in drawn geometries :pull:`9`
* ``feat``: can save geometry features to file :pull:`9`
* ``feat``: add transect class for ATL14 data extraction :pull:`9`
* ``fix``: increase ``numpy`` version for compatibility with ``xarray`` 2022.06.0 :pull:`9`
* ``feat``: add widgets for ATL14/15 release and ATL15 resolution :pull:`8`
* ``feat``: can use variable ``cell_areas`` (for ATL15 Release-02) :pull:`8`
* ``feat``: can add ``geopandas`` ``GeoDataFrames`` to maps to calculate regional time series :pull:`8`
* ``refactor``: only add textual popups for the added layer :pull:`8`
* ``feat``: add transect plot :pull:`7`
* ``feat``: add optional background layers :pull:`7`
* ``feat``: add ``postBuild`` with ``imageservice`` :pull:`6`
* ``feat``: observe changes in ATL15 time lag :pull:`5`
* ``feat``: add draw control for extracting geometries :pull:`5`
* ``docs``: add initial user documentation :pull:`4`
* ``feat``: add conversion module to convert to ``zarr`` :pull:`4`
* ``docs``: minimize build to prevent overutilization :pull:`4`
* ``refactor``: use ``imshow`` from ``xarray`` :pull:`3`
* ``feat``: enable contextual popups :pull:`2`
* ``feat``: add initial github actions workflow :pull:`1`
* ``feat``: initial commit |tada|

.. __: https://github.com/tsutterley/IS2view/releases/tag/0.0.1

.. |tada|    unicode:: U+1F389 .. 	PARTY POPPER
