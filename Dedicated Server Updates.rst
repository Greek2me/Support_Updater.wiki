.. image:: https://bitbucket.org/repo/gRgR65/images/2414073892-support_updater%20preview.gif
   :alt: support_updater preview.gif

To enable dedicated server updates:

1. Download Support_Updater.zip and place it in your Blockland/Add-Ons.
2. Download this file and place it in Blockland/config: `http://mods.greek2me.us/storage/Support_Updater/main.cs <http://mods.greek2me.us/storage/Support_Updater/main.cs>`_.
	* This file allows updates to take place before add-ons are loaded.
3. Add this line to Blockland/config/client/prefs.cs::

	$Pref::Updater::DedicatedServerUpdates = true;

That's it!