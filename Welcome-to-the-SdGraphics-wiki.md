This is my first Wiki and my first public Github project. Please be tolerant. The code is currently not documented, and there is no help file yet.

# What is SdGraphics?
SdGraphics is a Windows program that reads text files from the output of
<a href="http://www.lynette.org/sd/download-pc.html">Sd</a>,
which is "a square dance caller's helper", and produces a PDF file with pictures of the dancer
formations after each call. The program can also produce a zip file with all formation pictures (jpg).
This zip file can be read by an included html file (Web/index.html) where the pictures and corresponding calls can be
displayed one by one.

## Sd instructions
1. Edit the sd.ini file
2. Create a new file for each tip.
3. End each sequence.

### Sd ini file
`[Options]`  
`concept_levels`  
`keep_all_pictures`  
`print_length 80`  
`singlespace`  
`no_warnings`  
`new_style_filename`

## Using SdGraphics
Start by opening a Sd file from the File menu.
A PDF page will be produced and displayed with the current settings.
Change settings and click Redraw, and the PDF page will be updated.

### Settings
<table>
<tr>
<th>Setting</th><th>Comment</th>
</tr><tr>
<td>Line height</td><td>pixels</td>
</tr><tr>
<td>Blank space</td><td>pixels</td>
</tr><tr>
<td>Margin top</td><td>pixels</td>
</tr><tr>
<td>Margin bottom</td><td>pixels</td>
</tr><tr>
<td>Max line length</td><td>pixels</td>
</tr><tr>
<td>Break lines></td><td>Check if lines longer than Max line length should be broken</td>
</tr><tr>
<td>Dancer size</td><td>pixels</td>
</tr><tr>
<td>Nose size</td><td>pixels</td>
</tr><tr>
<td>View</td><td>See below</td>
</tr>
</table>

## Features
### Views
You can select bewteen two different views: Caller view and Dancer view.
#### Caller view
In Caller view the formations are printed as seen from the caller. Dancers have their par number printed. The caller is not shown.
#### Dancer view
This view is intended to make it easier for single dancers to practise by displaying the PDF file on a smartphone.
In Dancer view the formations are rotated so the nose of a selected dancer is always up. The position of the caller is shown. No pair numbers ar printed, but the selected dancer has a red mark in the center. It is also possible to put a mark on the selected dancer’s partner.
### Columns
You can select between one or two columns in the PDF file. Two columns may result in problems if the formation is very wide (split phantom tidal lines
### Create zip file with pictures
Check "Create Zipfile" and a zip file will be created in the same folder as the Sd file when you open a Sd file, or when you click "Redraw".
The zip file will contain jpg files for all formations, with Comment and Copyright Exif tags set. The Comment text is the call name.
### View zip file with browser.
Open Web/index.html in a browser, and select the zip file, and click "Start". The starting formation and the first call will be displayed.
Click "Next" and the resulting formation will be displayed. Click "Next" again, and the current formation and next call will be diplayed.
Continue clicking "Next" to step forward until the end of the tip. Clicking ""Prev" will back to the previous call.