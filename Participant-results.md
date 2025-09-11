# Preparing Your Participant Data   
This section explains how to prepare all the unique data (numbers, text, and images) for each participant. This data will eventually be organized into a "Compilation Excel File" that MCR will use.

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

## B. Compile Data into the Compilation Excel File  
The "Compilation Excel File" is the single source of truth for MCR. It consolidates all your individualized text, numerical, and image path data. This Excel file must contain three specific sheets, renamed exactly as follows:
* text_data
* image_data
* formatting

> _See Figure X for an example layout of the Compilation Excel File with the three sheets renamed on the bottom of the fram._

**Note:** If your reports do not include images, or do not require text formatting, you can leave the **image_data** or **formatting** sheets blank. MCR is designed to ignore absent or empty data in these sheets.

![image](https://drive.google.com/uc?export=view&id=13rvraEpY6cBuubySNJd0zLB1AL1CBV2E)

### Sheet 1: _text_data_  
This sheet holds all the individualized numerical and text results that MCR will insert into your template's placeholders.  
  
**Structure:** 
* **Each row = one participant's results.**   
* **Each column = individualized data** inserted into template placeholders.  
* **First Column:** The header for the first column must be some identifier for a participant ID (e.g., participant_id, ID, PID, etc), as the unique IDs will be used to name, and subsequently identify, the output report files.                                                                                                                              **Subsequent Columns:** Headers for all other columns must exactly match the text placeholders in your template (e.g., participant_name, average_score).
  
**Content:** To fill the text_data sheet, simply copy and paste your prepared participant data (text and numerical data) into this sheet.
  
**Flexibility:** The order of your columns does not need to match the order of placeholders in your report. A single column header (and its data) can be used to populate multiple identical placeholders within your template.

> See Figure 4 above as an example of how to arrange individual participant results on the text_data sheet in the Compilation Excel file. 

### Sheet 2: Image_data 
The Image_data sheet provides MCR with all the necessary information to locate, place, and size each individualized image in your reports.

**Required Headers:** Rename the first seven columns exactly as shown below:
1. participant_id
2. slide (or page_number if preferred for clarity; ensure consistency in instructions)
3. Imgpath
4. top
5. left
6. height
7. width 

**Column Details:**
1. **participant_id:** The ID of the participant for whom the image is intended. This ID will repeat for every image associated with that participant. For example, if each participant has 3 unique images, their ID will appear on 3 separate rows.
2. **slide (or page_number):** The page number (or slide number for PowerPoint templates) where this specific image should be inserted. For example, if you have three individualized images that you want to appear on the third, fifth, and tenth page of the template, insert a “3, 5, 10” downwards per row. 
3. **Imgpath:** The full file path to where each individualized image is stored. MCR uses this to find and insert the image. Please reference Appendix 1 for further explanation on how to copy a file source pathway, and easy methods for auto-populating pathway rows in excel.
** Quick Tip for File Paths:** To quickly get a file path in Windows, hold Shift, right-click on the image file, and select "Copy as path." You can then paste it into Excel. You might need to remove quotes. For large numbers of images, consider using Excel formulas or a script to generate these paths automatically.
4. & 5. **top & left:** These numerical values specify the exact coordinates (in inches) from the top and left edges of the page where the image should be placed. Please refer to Appendix 2 for further explanation on how to find out your image placement dimensions.  
Tip for Placement: To find these coordinates, you can temporarily insert a dummy image into your template (Word/PowerPoint), position it exactly where you want, and then check its "Format Picture" or "Size and Position" settings to find its Horizontal and Vertical positioning.
6. & 7. **height & width:** These values change the aspect ratio of your image, by defining the height and width of the image. Filling these column cells with “-1” will indicate to MCR that no changes are to be made on an image’s aspect ratio.
Recommendation: We strongly recommend saving your images at their desired size and aspect ratio before inserting them. Then, in these columns, enter -1 to maintain the image's original dimensions and aspect ratio, preventing distortion.

> (See Figure X for an example of data arrangement in the image_data sheet.)

![image](https://drive.google.com/uc?export=view&id=1t19eownwGllmo48rhTgUdPc-wdaKV2TW)



#### Sheet 3: Formatting data
The formatting data sheet is utilized if subscripting or superscripting is required for any text and numerical data present in the "text_data" sheet of the Compilation Excel file. While MCR is able to format compiled text and numeric data from the "text_data" sheet to match that of specific text placeholders in a template, MCR does have difficulty inputting sub- and superscript formats. Therefore, the "formatting" sheet can be used to help correct this. If no subscripting or superscripting is required, the "formatting" sheet can be left blank and this step can be ignored. 

The first step is to include any text or numerical data in need of superscript or subscript formatting in the "text_data" sheet. Any text data that is in need of superscript or subscript formatting on the "text_data" sheet must be encased by brackets (e.g., “{“ and “}” ), similar to how text placeholders are created in a template. Any text or numeric data encased by these brackets will signify to MCR that these data need replacing. Refer to the images above to see an example of inserted text data in need of subscript and superscript formatting in the "text_data" sheet (i.e., "{H2SO4}"). 

If subscripting or superscripting is required for inserted text_data items, fill the "formatting" sheet with the following headers: "text", "type", "start", "length". The "text" header column will be filled with an text or numeric data present in the "text_data" sheet that requires subscripting or superscripting. The "type" header column will either be "superscript" or "subscript", depending on the type of formatting required. The "start" column is filled with numeric values to indicate the character location where formatting should take place. The "length" column is filled with numeric values to indicate the length of characters to format, beginning at the start location. If multiple types of formatting are required for the same text data (e.g., a word needs both superscript and subscript formatting, or a word has formatting located at start different locations), include multiple rows with repeated text data, and change the instructions as necessary until the word is formatted as desired. See the figure below for an example how "m3" and "H2SO4" were formatted with the goal of replacing the bracketed words in the "text_data" sheet  with "m<sup>3</sup>" and "H<sub>2</sub>SO<sub>4</sub>" for insertion into the template.

![image](https://drive.google.com/uc?export=view&id=19fsk9OujfNDyJ_xHzevh7JApKFXuo1JJ)

### Final Step:
Save your Compilation excel document as an “.xlsx” file.
