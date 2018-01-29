This document is designed to serve as a user guide for OEH & NPWS heritage officers.

ASDST (Aboriginal Sites Decision Support Tools) is an ArcGIS extension that helps manage GIS data and analyses involved in providing spatial support for projects concerning Aboriginal heritage within NSW.

ASDST is specifically designed to work within ArcMap. It is used to build map documents and file geo-databases within the context of an ASDST Project and to assist in the spatial analysis of the data.
![example](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/asdst_clip.PNG)

A valid ASDST project will contain layers derived from state-wide model data that have been built and stored locally within a project directory for a defined Area of Interest (AOI).
![layers](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/asdst_layers.PNG)

Statistics indicating a cultural loss since white invasion will be tabulated.
![project loss](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/asdst_project_loss.PNG)

Optionally statistics for sub-regions such as those associated with conservation can be tabulated.
![example](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/asdst_example.PNG)

Future development of ASDST will hopefully enable reporting and charting of the derived information.
ASDST v1.0.0 has been developed and tested with ArcGIS 10.4, and at this stage unfortunately suffers from a Python Addin bug that causes the addin to miss defined application events. Workaround procedures must be used. This bug was introduced in ArcGIS 10.2 and has been addressed in ArcGIS 10.5.1:
> from ArcGIS 10.5.1 Issues Addressed List: https://support.esri.com/en/download/7514
> BUG-000103736 Python add-in extensions are not turned on by default even if self.enabled is set to True.
> https://community.esri.com/thread/199743-problems-with-event-handlers-not-firing-in-python-add-in-extensions

