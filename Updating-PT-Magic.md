### Follow the steps below any time you update PTMagic.

- **Important**: Do not delete the files or folders in your already existing **PT Magic** installation before copying the update files in the steps listed below. Otherwise your settings are lost and you have to replace them with default ones or create new settings.  

- To prevent accidentally over-writing your settings, the following files are **never** included in the main folder of the release: **settings.analyzer.json, settings.general.json, settings.secure.json, appsettings.json (Monitor)** and the entire **_presets** folder.

- Updates of PT Magic usually **do not require any settings changes!**   If so, they will be highlighted in the release notes.

### Update Instructions:

1. Always **Backup** your current installation of PTMagic in case of an unforeseen problems.

2. **Download** latest release (ZIP) of PT Magic:

   https://github.com/PTMagicians/PTMagic/releases  

3. **Unpack** the ZIP file to a temporary location

4. **Stop** _PT Magic_ and the _PT Magic Monitor_ by simply closing the appropriate command line windows

5. **Navigate** to the folder _PT Magic_ inside your newly unpackend folder _PTMagic.x.y.z_

6. **Copy** all files (including the folder _Monitor_) from this folder into your old and already existing _PT Magic_ directoy and select "Yes" if you are asked to overwrite existing files. 

   **ATTENTION** To make that clear, simply copy the files located in _PT Magic_ of your newly downloaded and unpacked release to your already existing _PT Magic_ folder!

7. **Run** "Start PTMagic.cmd" to start the bot

8. **Run** "Start PTMagic Monitor.cmd" to start the monitoring service  