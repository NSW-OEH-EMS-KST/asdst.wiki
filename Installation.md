You must first download the ASDST add-in extension file asdst_addin.esriaddin. The latest version of this file is within this repository's code. The direct link is

https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/asdst_addin/asdst_addin.esriaddin

Download the file to your computer.
[[https://github.com/NSW-OEH-EMS-KST/asdst/blob/master/img/downloadaddinannotated.png]]

To understand ArcGIS add-in installation refer to the ArcGIS online help for sharing and installing add-ins:

http://desktop.arcgis.com/en/arcmap/latest/analyze/python-addins/sharing-and-installing-add-ins.htm

Note that due to the lock-down of computers by BIS, the standard method of using the ArcGIS Add-In Installation Utility described above will fail unless you have administrator privileges for your PC.

It is likely that you will need to manually copy the add-in file to a “well-known folder” so that ArcGIS can find the add-in.

From the ArcGIS 10.1 Help:
>
Add-ins are automatically discovered when ArcGIS for Desktop is started in a per user/per desktop version well-known folder.
>
For example:
>
Vista/7 : C:\Users\<username>\Documents\ArcGIS\AddIns\Desktop10.1
XP      : C:\Documents and Settings\<username>\My Documents\ArcGIS\AddIns\Desktop10.1
>
Remember that a restart of ArcMap will be required after you copy the file to your well-known location.

For a machine running Windows 10 and ArcGIS 10.4.1, the relevant WKT is

C:\Users\USERNAME\Documents\ArcGIS\AddIns\Desktop10.4