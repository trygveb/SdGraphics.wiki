
# What is SdGraphics?
SdGraphics is a Windows program that reads text files from the output of
<a href="http://www.lynette.org/sd/download-pc.html">Sd</a>,
which is "a square dance caller's helper", and produces a PDF file with pictures of the dancer
formations after each call. There is an overview <a href="https://github.com/trygveb/SdGraphics#readme">here</a>

# Workflow

## 1. Create a Sd file
1. Edit the sd.ini file
2. Use Sd to create one file for each tip. Use extension .txt for the Sd output file.
3. End each sequence.

#### Sd ini file
`[Options]`  
`concept_levels`  
`keep_all_pictures`  
`print_length 80`  
`singlespace`  
`no_warnings`  
`new_style_filename`

## 2. Use SdGraphics
Start by opening a Sd file from the File menu.
The GraphicsForm window will be displayed with the current configuration.
Change configuration and click Redraw, and the GraphicsForm  will be updated.

### Configuration
Configuration values are split in _Preferences_ and _Settings_. 
Preferences are coupled to the values in the main form, and changes are automatically saved when you close the form.
The Settings are displayed and edited in the Settings form. To save them, the user must click on the Save button.
Saved configuration values will be used the next time you start the application.
See the help file for documentation of each Configuration value.

## 3. View Output
### Zip file
If you have selected the "Create zip file" option you will have a zip file with formation pictures in the same folder as the Sd file
and with the same name as the Sd file, but with extension zip instead of txt. 
Open ZipViewer.html in your browser, and select the zip file, and click the Start button.
Step through the tip by clciking Next until you reach the end of the tip.
ZipViewer.html is located in the Web folder in the SdgRaphics installation folder (Default: C:\Program (x86)\TgbData\SdGraphics\Web.
You can also download ZipViewer.html and zipfiles to your smartphone.

### PDF file
The PDF file is displayed in a Print Preview window when you select File/Print in the GraphicsForm Menu.
The file will be printed **on your standard printer** if you click the printer icon. 
Note that you will not get the opportunity to select printer.
If you want to save the PDF file on disk, you have to change your standard printer to "Microsoft Print to PDF".
After saving the PDF file on diak, you can downlaod it to your smartphone.

# Features
## Views
You can select bewteen two different views: Caller view and Dancer view.
#### Caller view
In Caller view the formations are printed as seen from the caller. Dancers have their par number printed. The caller is not shown.
### Dancer view
This view is intended to make it easier for single dancers to practise by displaying the PDF file on a smartphone.
In Dancer view the formations are rotated so the nose of a selected dancer is always up. The position of the caller is shown. No pair numbers ar printed, but the selected dancer has a red mark in the center. It is also possible to put a mark on the selected dancer’s partner.
## Columns
You can select between one or two columns in the PDF file. Two columns may result in problems if the formation is very wide (split phantom tidal lines
## Create zip file with pictures
Check "Create Zipfile" and a zip file will be created in the same folder as the Sd file when you open a Sd file, or when you click "Redraw".
The zip file will contain jpg files for all formations, with Comment and Copyright Exif tags set. The Comment text is the call name.
## View zip file with browser.
Open Web/index.html in a browser, and select the zip file, and click "Start". The starting formation and the first call will be displayed.
Click "Next" and the resulting formation will be displayed. Click "Next" again, and the current formation and next call will be diplayed.
Continue clicking "Next" to step forward until the end of the tip. Clicking ""Prev" will back to the previous call.

# Developer info
User defined configuration is handled by two classes derived from 
[System.Configuration.ApplicationSettingsBase](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.applicationsettingsbase?view=net-5.0),
 using the   [LocalFileSettingsProvider Class](https://docs.microsoft.com/en-us/dotnet/api/system.configuration.localfilesettingsprovider?view=net-5.0) to persist data between sessions.
The two classes are Preferences and UserSettings. Each class has corresponding value class (PreferencesValues and SettingsValues).
The value classes are persisted in Json format.
The difference between the classes is that Preferences are coupled to the values in the main form, and changes are automatically persisted when you close the form.
The Usersettings are displayed and edited in the Settings form. To persist them, the user must click on the Save button.

See the code or the help file for documentation of each value..


