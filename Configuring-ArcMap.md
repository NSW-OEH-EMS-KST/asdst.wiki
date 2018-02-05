To view installed add-ins within ArcMap, run the 'Add-in Manager' command.

![ArcMap Add-In Manager Command](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/addinmanagercommand.png)

The Add-In Manager window will open and if ArcMap has successfully found the ASDST add-in it will appear in the list of available add-ins.

![ArcMap Add-In Manager Window](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/addinmanagerwindow.png)

If the ASDST add-in is not listed, revisit the previous section and follow the instructions closely. If you feel that everything should be correct but the add-in is not found by ArcMap then raise an issue within this repository.

https://github.com/NSW-OEH-EMS-KST/asdst/issues

Assuming you have reached the stage where the ASDST add-in is listed within the Add-In Manager window, expand the 'Types' tree branches. You should see several command buttons, one toolbar and one extension. These are the resources that the add-in provides to ArcMap.

![Expand the ASDST add-in types within the Add-in Manager](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/addinmanagerwexpandtypes.png)

Having confirmed that the ASDST add-in has been successfully 'installed' it is now time to have ArcMap load the extension. Run the ArcMap Extensions command.

![ArcMap Extensions Command](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/extensionscommand.png)

This will open the Extensions window. Check the box next to ASDST to enable the extension within ArcMap.

![ArcMap Extensions Window](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/extensionswindow.png)

Close the window. 

Now the ASDST toolbar can be exposed for your use. Right-click with the mouse pointer on an empty part of a toolbar panel area and click 'ASDST'.

![Expose ASDST Toolbar](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/exposetoolbar.png)

The ASDST toolbar should now be visible somewhere within one of your toolbar panels. 

![ASDST Toolbar](https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/asdsttoolbar.png)

For more complete information on customising the ArcMap user interface see

http://desktop.arcgis.com/en/arcmap/latest/get-started/customizing-the-ui/about-configuring-the-user-interface.htm

Once the add-in has been installed, the extension activated and the toolbar exposed we are ready to use the ASDST.

**BUG WORKAROUND**

ASDST v1.0.0 has been developed and tested with ArcGIS 10.4, and at this stage unfortunately suffers from a Python Addin bug that causes the addin to miss defined application events. A workaround procedure must be used. This bug was introduced in ArcGIS 10.2 and has been addressed in ArcGIS 10.5.1:
> from ArcGIS 10.5.1 Issues Addressed List: https://support.esri.com/en/download/7514
> BUG-000103736 Python add-in extensions are not turned on by default even if self.enabled is set to True.
> https://community.esri.com/thread/199743-problems-with-event-handlers-not-firing-in-python-add-in-extensions

The workaround is that *EACH TIME YOU START ARCMAP AND WISH TO USE THE ASDST EXTENSION*, you must go into the 'Extensions' dialog box as described above, *unselect ASDST then reselect ASDST*. Only by doing this will ArcMap properly load the extension. 

Before doing this, after initial installation and exposure of the toolbar, the tools will appear disabled. Once the above procedure has been carried out, tools will be enabled (some always, other dependent upon the state of the map).

