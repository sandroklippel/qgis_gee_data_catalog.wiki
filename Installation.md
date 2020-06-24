
# Installation instructions

## Requirements

 - QGIS version 3.10 or higher.
 - Internet connection (for install and use).
 - Google Earth Engine activated account. If you don’t have one, sign-up here: https://earthengine.google.com/signup/.

## Steps

The simplest way to make it work is to install [Google Earth Engine Plugin](https://plugins.qgis.org/plugins/ee_plugin/) first. Alternatively, you can install the python [earthengine-api](https://pypi.org/project/earthengine-api/) and jump to step 3. 
However, do you have to go through authentication process yourself.

1. Go to **Plugins -> Manage and Install Plugins...** select "Google Earth Engine" and click on "Install Plugin" push button:

![Install GEE Plugin](img/install_geeplugin.png)

2. It may take some time to install. Once completed, the browser will automatically open and you will be asked to authenticate with a Google Account. Follow the instructions. Copy the code and past it in an window like the bellow:

![Authenticate](img/authenticate.png)

3. Finally, install the the Google Earth Engine Data Catalog plugin. 
<!-- 4. Make sure you have checked the option "Show also experimental plugins" in "Settings": -->

<!-- ![Option experimental plugins](img/showalso.png) -->

4. Select "Google Earth Engine Data Catalog" from plugins list and click on "Install Plugin" push button:

![Install GEE Data](img/install_geedata.png)

5. Done! Access it in menu bar under "Plugins":

![Plugins menu](img/pluginmenu.png)