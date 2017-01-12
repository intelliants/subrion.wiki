Starting from 3.0 version Subrion CMS has the *Remote Plugin Installation* feature.  It allows to install any available plugin in seconds.

There are several steps you need to perform to install any plugin:

1. Log into the Subrion Admin Dashboard
2. go to Extensions -> Plugins
3. go to Available Plugins tab
4. change the Mode (at top right) from `Local` to `Remote`
5. choose the needed plugin and click on `Install` button (download icon at right)

!plugin_1.png!

You can also install any plugin for the Subrion CMS via **Local plugins installation** method.

#### Upload files 

1. Download plugin from http://www.subrion.org/plugins/
2. Unpack it using any packager that supports ZIP archives
3. Rename the folder with plugin files from `plugin_name_plugin_version` to `plugin_name`. *Example*: rename **privatemessages_3.2.0** folder to **privatemessages** folder.
4. Upload `plugin_name` directory to your subrion directory `../plugins/` folder.

#### Admin Dashboard installation

1. Login to your Subrion Admin Dashboard
2. Go to Extensions -> Plugins
3. You should see your uploaded plugin in the **Available Plugins** tab
4. find uploaded plugin and click on `Install` button.

> **NOTE** If you want to install the Premium Radius Search plugin then you will not find this plugin in the appeared list of plugins in the 'Available Plugins' tab. You need to install Premium Radius Search plugin by using 'Local plugins installation' method.

Some plugins require more actions for the correct installation. Read Installation information in the docs section for each plugin.