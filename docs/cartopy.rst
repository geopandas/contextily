Adding a basemap to a Cartopy map
=================================

You can use :func:`contextily.add_basemap` on a Cartopy ``GeoAxes``.
Set the map extent first so contextily fetches tiles for the area you want.
Pass the coordinate reference system **of the axes** to ``add_basemap``
so it can warp the tiles to match the map.

For example, this map shows central London in the British National Grid
(EPSG:27700). The marker and the bounding box are given in longitude and
latitude, so they use Cartopy's ``PlateCarree()`` instead:

.. code-block:: python

   import cartopy.crs as ccrs
   import contextily as cx
   import matplotlib.pyplot as plt

   lonlat = ccrs.PlateCarree()
   ax = plt.axes(projection=ccrs.epsg(27700))
   ax.set_extent([-0.18, -0.08, 51.48, 51.53], crs=lonlat)
   ax.plot(-0.1276, 51.5072, "o", transform=lonlat, zorder=2)

   cx.add_basemap(ax, source=cx.providers.OpenStreetMap.Mapnik, crs="EPSG:27700")
   plt.show()

This example downloads OpenStreetMap tiles. To use a local georeferenced
raster instead, pass its path as ``source`` and keep the same ``crs``.
If the axes themselves use Web Mercator (EPSG:3857), you can omit ``crs``,
which is contextily's default.

Use Cartopy 0.18 or newer: earlier versions used a different default image
origin, which could display the basemap upside down.
