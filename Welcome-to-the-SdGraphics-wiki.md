This is my first Wiki and my first public Github project. Please be tolerant. The code is currently not documented, and there is no help file yet.

# What is SdGraphics?
SdGraphics is a Windows program that reads text files from the output of Sd, which is "[a square dance caller's helper](http://www.lynette.org/sd/sd_doc.html#Intro)", and produces a set of pages with pictures of the dancer formations after each call. The pages can be printed.
If you ar not familiar with Sd, this program is not intended for you.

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
