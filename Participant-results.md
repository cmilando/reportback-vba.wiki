# Preparing Your Participant Data   
This section explains how to prepare all the unique data (numbers, text, and images) for each participant. This data will eventually be organized into a "Master Excel File" that MCR will use.

## A. Generate Individualized Data   
Any software (e.g., RStudio, Python, Excel formulas, or even manual entry) can be used to generate the specific numerical, text, and graphical results for each participant. What’s most important, is how the text and numerical data is saved and compiled. 
### **Numerical & Text Data** 
* You will compile your data into a spreadsheet format, <u>and save it as an .xlsm file</u>. 
* Data is organized as **one row per participant** and **columns representing each piece of individualized data**. (i.e., within the excel sheet, column headers correspond to the text placeholders in the report back template, and sheet rows are individual participants' text and numeric results). 
* The first column header is the participant ID. It is important to keep participant ID as the first column, as it is also used to name the output report files. Subsequent headers must match the text placeholders in the report back template, however they do not have to match the order of which they appear in the report template. 
> For example, if you have the text placeholders: {participant_name}, {average_score}, {recommendation_text}, in your template, your column headers would be: study_ID | participant_name | average score | recommendation_text.   
* A single header title can be used to populate multiple, identical placeholders in the template file. Figure 2 provides an example of how individualized text could be organized and inserted into a template to create individualized reports. 

### **Graphical Data (Images)** 
* Save your graphs, charts, or other images in .jpeg format. (e.g., NO2_image01.jpeg)
* When saving,  give each image file a unique, descriptive name. We highly recommend including the participant ID in the filename for easy identification (e.g., NO2_winteraverage_PID1.jpg, NO2_winteraverage_PID2.jpg)
* Group similar images into dedicated folders (e.g., a folder for "NO2 Graphs", another for "Health Charts"). This makes it much easier to manage file paths later.

## A. Compile Data into the Master Excel File  
The "Master Excel File" is the single source of truth for MCR. It consolidates all your individualized text, numerical, and image path data. This Excel file must contain three specific sheets, renamed exactly as follows:
* text_data
* image_data
* formatting

Once all of the individualized text and numeric, and graphical data have been produced, it is time to compile the data into a master Excel file. Your Excel file will have three sheets. The first sheet must be renamed “text_data”, the second sheet must be renamed “image_data”, and the final sheet must be renamed "formatting". If your reports do not include either text or image data, or need further text formatting, it’s okay to leave the cells in each of the sheets blank, MCR knows to ignore blank or absent data and will still run. See Figure below as an example layout of a master Excel file, with the three sheets renamed on the bottom of the frame.

![image](https://drive.google.com/uc?export=view&id=13rvraEpY6cBuubySNJd0zLB1AL1CBV2E)

#### Sheet 1: Text_data
For the sheet of text and numerical results, each worksheet row corresponds to results for an individual participant, with columns representing results to be inserted into the report-back template. To fill this sheet, simply copy and paste your individualized text and numeric data from your compiled .xlsm file into this sheet. See Figure 4 above as an example of how to arrange individual participant results on the "text_data" sheet in the master Excel file.

#### Sheet 2: Image_data
For the sheet of graphical results, each row corresponds to a single graphical result for a specific participant, and contains the graphical result file path, report-back page number, and insertion parameters (e.g., changes to the image aspect ratio, distance from the top or side of the specified page). Rename the first four header columns to be: “participant_id”, “slide” “Imgpath”, “top”, “left”, “height”, “width”. The first column will contain participant id numbers. A participant ID number will repeat as many times as there are number of individualized images that will be inserted in the report back template. For example, if each participant report will be populated with 3 individualized graphic images, participant ID’s will repeat in increments of three. The second column will contain the page (or slide number) in which specific images will be compiled into the report back. For example, if the three individualized images are on the third, fifth, and tenth page of the template, insert “3, 5, 10” downwards per row.  The third column contains the file path name for each individualized graphic image, and will be used to pull each individualized image from its file location source to be inserted into the template. Please reference Appendix 1 for further explanation on how to copy a file source pathway, and easy methods for auto-populating pathway rows in excel. The fourth and fifth column will tell MCR where to place each image on the template page. Please refer to Appendix 2 for further explanation on how to find out your image placement dimensions.  The final two columns are used to change the aspect ratio of your image. We recommend saving your image in the desired size/aspect ration for your template, and filling these column cells with “-1” to indicate no changes to be made on an image’s aspect ratio.
![image](https://drive.google.com/uc?export=view&id=1t19eownwGllmo48rhTgUdPc-wdaKV2TW)


#### Sheet 3: Formatting data
The formatting data sheet is utilized if subscripting or superscripting is required for any text and numerical data present in the "text_data" sheet of the master Excel file. While MCR is able to format compiled text and numeric data from the "text_data" sheet to match that of specific text placeholders in a template, MCR does have difficulty inputting sub- and superscript formats. Therefore, the "formatting" sheet can be used to help correct this. If no subscripting or superscripting is required, the "formatting" sheet can be left blank and this step can be ignored. 

The first step is to include any text or numerical data in need of superscript or subscript formatting in the "text_data" sheet. Any text data that is in need of superscript or subscript formatting on the "text_data" sheet must be encased by brackets (e.g., “{“ and “}” ), similar to how text placeholders are created in a template. Any text or numeric data encased by these brackets will signify to MCR that these data need replacing. Refer to the images above to see an example of inserted text data in need of subscript and superscript formatting in the "text_data" sheet (i.e., "{H2SO4}"). 

If subscripting or superscripting is required for inserted text_data items, fill the "formatting" sheet with the following headers: "text", "type", "start", "length". The "text" header column will be filled with an text or numeric data present in the "text_data" sheet that requires subscripting or superscripting. The "type" header column will either be "superscript" or "subscript", depending on the type of formatting required. The "start" column is filled with numeric values to indicate the character location where formatting should take place. The "length" column is filled with numeric values to indicate the length of characters to format, beginning at the start location. If multiple types of formatting are required for the same text data (e.g., a word needs both superscript and subscript formatting, or a word has formatting located at start different locations), include multiple rows with repeated text data, and change the instructions as necessary until the word is formatted as desired. See the figure below for an example how "m3" and "H2SO4" were formatted with the goal of replacing the bracketed words in the "text_data" sheet  with "m<sup>3</sup>" and "H<sub>2</sub>SO<sub>4</sub>" for insertion into the template.

![image](https://drive.google.com/uc?export=view&id=19fsk9OujfNDyJ_xHzevh7JApKFXuo1JJ)

### Final Step:
Save your master excel document as an “.xlsx” file.
