Individualized data that will be inserted into each participant’s report back will need to be prepared prior to compilation. Individualized numerical, text and graphical results can be generated from participant data using any software of choice. Once produced, all numerical and text results must be saved in an excel file (.xlsx) and graphical results must be saved as images (e.g., .jpg, .tiff, .png). 

### Compiling individualized text and numerical data:
Use a preferred software to generate the individual text and numeric data that will be inserted into each individualized report back. For example, functions in RStuido can be used to extract each participant’s average results, and ifelse statements to produce words or sentences based on their data. Text data can also be copy-pasted or inserted by-hand – it is all up to the researcher’s discretion and time allotment. What’s most important, is how the text and numerical data is saved and compiled.

Individualized text must be contained in a single sheet of an excel workbook, and saved as an .xlsm file. Text and numeric data must be organized with each worksheet row corresponding to an individual participant’s results, and columns representing the individualized results to be inserted into the report-back template. The first column header is the participant ID (and will be used to name the output report files) and subsequent headers must match text placeholders in the report back template. Figure 2 provides an example of how individualized text is organized and will be inserted into a template to create individualized reports. Header order does not need to match the order of the placeholders in each report. A single header title can be used to populate multiple, identical placeholders in the template file.

![image](https://drive.google.com/uc?export=view&id=1GMguELgExgn43u2LamQ8BPUHDjx7NdAU)(If the image above does not load, refresh this page)

### Graphic data
Use a preferred software program to generate the individual graphical image data that will be inserted into each individualized report back. Images must be saved in .jpeg format and saved with a unique name. We suggest saving all images with similar file-type names using each image’s corresponding participant id as a unique identifier for each file (eg: NO2_winteraverage_PID1, NO2_winteraverage_PID2…). Images that are similar in type should be grouped by folder. This will be helpful later when file path names of each image file will need to be inserted (or copied) into the master excel file.  
![image](https://drive.google.com/uc?export=view&id=1KpFYBjZrA1wvqbY325Ha4HCuTy8V_80w)


### Compiling individualized data into a master excel file:
Once all of the individualized text and numeric, and graphical data have been produced, it is time to compile the data into a master Excel file. Your Excel file will have three sheets. The first sheet must be renamed “text_data”, the second sheet must be renamed “image_data”, and the final sheet must be renamed "formatting". If your reports do not include either text or image data, or need further text formatting, it’s okay to leave the cells in each of the sheets blank, MCR knows to ignore blank or absent data and will still run. See Figure below as an example layout of a master Excel file, with the three sheets renamed on the bottom of the frame.

![image](https://drive.google.com/uc?export=view&id=13rvraEpY6cBuubySNJd0zLB1AL1CBV2E)

#### Sheet 1: Text_data
For the sheet of text and numerical results, each worksheet row corresponds to results for an individual participant, with columns representing results to be inserted into the report-back template. To fill this sheet, simply copy and paste your individualized text and numeric data from your compiled .xlsm file into this sheet. See Figure 4 above as an example of how to arrange individual participant results on the "text_data" sheet in the master Excel file.

#### Sheet 2: Image_data
For the sheet of graphical results, each row corresponds to a single graphical result for a specific participant, and contains the graphical result file path, report-back page number, and insertion parameters (e.g., changes to the image aspect ratio, distance from the top or side of the specified page). Rename the first four header columns to be: “participant_id”, “slide” “Imgpath”, “top”, “left”, “height”, “width”. The first column will contain participant id numbers. A participant ID number will repeat as many times as there are number of individualized images that will be inserted in the report back template. For example, if each participant report will be populated with 3 individualized graphic images, participant ID’s will repeat in increments of three. The second column will contain the page (or slide number) in which specific images will be compiled into the report back. For example, if the three individualized images are on the third, fifth, and tenth page of the template, insert “3, 5, 10” downwards per row.  The third column contains the file path name for each individualized graphic image, and will be used to pull each individualized image from its file location source to be inserted into the template. Please reference Appendix 1 for further explanation on how to copy a file source pathway, and easy methods for auto-populating pathway rows in excel. The fourth and fifth column will tell MCR where to place each image on the template page. Please refer to Appendix 2 for further explanation on how to find out your image placement dimensions.  The final two columns are used to change the aspect ratio of your image. We recommend saving your image in the desired size/aspect ration for your template, and filling these column cells with “-1” to indicate no changes to be made on an image’s aspect ratio.
![image](https://drive.google.com/uc?export=view&id=1t19eownwGllmo48rhTgUdPc-wdaKV2TW)


#### Sheet 3: Formatting data
to update

Save your master excel document as an “.xlsx” file.
