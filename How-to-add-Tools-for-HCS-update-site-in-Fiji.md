== Set up the TDS update site in your Fiji installation<br>  ==

*get the latest [http://fiji.sc/Fiji Fiji] version installed or update your Fiji installation
**for Fiji users: how to install TDS update site
**for developers: how to upload scripts/plugins to TDS update site (or even create your own update site)
<br>

===How to update Fiji and get the macros/plugins from TDS (MPI-CBG)===

*this is for Fiji users
*go to the menue 'Help' and the Update Fiji command
[[Image:Fiji_UpdateFiji.png‎|300px]]

<br>
*click the button 'Manage update site' to add the TDS update site
[[Image:Fiji_UpdateFijiAdvandedMode.png|800px]]

<br>
*click 'Add' and enter any name for the TDS update site
*enter URL: <pre>http://sites.imagej.net/TDS/</pre>
*if you want to develop and upload plugins or scripts then enter Host: <pre>webdav:TDS</pre>
*click somewhere and then 'Close'
[[Image:Fiji_AddUpdateSite.png|700px]]

<br>
*you should see now TDS scripts or macros to be updated
*click 'Apply Changes'
*to apply the updates go to 'Help'->'Refresh Menues'... or restart Fiji
[[Image:Fiji_RefreshMenues.png|250px]]

<br>
*the new installed TDS macros/plugins can be accessed via 'Plugins'->'TDS macros'
[[Image:Fiji_PluginsMacroTDS.png|350px]]

<br>

===How to upload macros/plugins for Fiji to TDS (MPI-CBG) update site===

*this is for Fiji developers (macros or plugins)

*copy the script/macro (.ijm) that you developed here: <pre>../Fiji.app/plugins/Scripts/Plugins/TDS macros/</pre>
*make scripts available in the menue go to 'Help'->'Refresh Menues'... or restart Fiji (see above)
[[Image:Fiji_FolderStructureMacros.png‎‎|600px]]

<br>
*install the TDS update site as described above
*go to the menue 'Help' and the Update Fiji command and click 'Advanced Mode'(see above)
*Select from 'View Options:' 'View local-only files'
[[Image:Fiji_UploadRemoveMacrosPlugins.png‎‎|600px]]

<br>
*Select your scripts and change 'Local-only' to 'Upload it'
*click 'Upload to server' and enter password (use TDS standard password or ask stoeter@mpi-cbg.de)
[[Image:Fiji_UploadRemoveMacrosPluginsPassword.png‎|300px]]

<br>
*now macro was loaded to Fiji plugin server, 'Upload Successfully'
[[Image:Fiji_UploadRemoveMacrosPluginsSuccess.png‎|250px]]

<br>
*check that kind of scripts are available on the Fiji server here:<pre>http://sites.imagej.net/TDS/plugins/Scripts/Plugins/TDS%20macros/</pre>
*...but, scripts are not installed yet on the server!!!
[[Image:Fiji_UpdateSiteTDS.png‎|250px]]

<br>
*go to 'Update Fiji' and 'Advanced Mode'
*select from 'View Options:' 'View files of the '[your name of TDS update site (see above)]' site'
*select your scripts and change 'Keep as is' to 'Install it'
*click 'Apply Changes', now macro was loaded to Fiji plugin server, 'Update Successfully' -> restart Fiji
*(after restart you need 'Update Fiji')

<br>
*to remove your scripts from Fiji server and change to 'Make obsolete/Remove it'
*click 'Upload to server' and enter password to remove script
*now macro was removed to Fiji plugin server, 'Upload Successfully'
