# Default Layers

In order to ease the use of CivilTools in a GIS context, the plugin requires that the user define default layers for various geometry types. These can be existing layers already in the project, or in a GeoPackage created by the plugin. Defining default layers must be accomplished before the various CAD tools can be used - a process known as "initializing the project."

# Initializing a Project

An open QGIS project can be initialized by opening the Plugins -> CivilTools menu and clicking the "Initialize Project" button. This will launch a popup dialog where the user can click a box to create a new GeoPackage of default layers (in which case the user will enter a name and location to save the file), or choose an existing layer for the various geometry types:

- points
- lines/polylines
- polygons
- TIN points
- TIN triangles
- grading points
- grading lines/polylines
- grading polygons
- corridor lines/polylines
- corridor polygons
- dimension points
- dimension lines

Because a large number of default layers must be specified, it is recommended to have the plugin create a new GeoPackage with everything pre-loaded. <br>

Once the appropriate options have been specified, click OK to initialize the project. Note that the default layers can be changed later, in the Settings -> Options menu.