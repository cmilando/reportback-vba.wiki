# 2.2. Participant Results: Preparing Your Participant Data   
This section explains how to prepare all the unique data (numbers, text, and images) for each participant. This data will eventually be organized into a "Compilation Excel File" that MCR will use.

## A. Generate Individualized Data   
Any software (e.g., RStudio, Python, Excel formulas, or even manual entry) can be used to generate the specific numerical, text, and graphical results for each participant. What’s most important, is how the text and numerical data is saved and compiled. 
### <u>Numerical & Text Data</u> 
* You will compile your data into a spreadsheet format, <u>and save it as an .xlsm file</u>. 
* Data is organized as **one row per participant** and **columns representing each piece of individualized data**. (i.e., within the excel sheet, column headers correspond to the text placeholders in the report back template, and sheet rows are individual participants' text and numeric results). 
* The first column header is the participant ID. It is important to keep participant ID as the first column, as it is also used to name the output report files. Subsequent headers must match the text placeholders in the report back template, however they do not have to match the order of which they appear in the report template. 
> For example, if you have the text placeholders: {participant_name}, {average_score}, {recommendation_text}, in your template, your column headers would be: study_ID | participant_name | average score | recommendation_text.   
* A single header title can be used to populate multiple, identical placeholders in the template file. Figure 2 provides an example of how individualized text could be organized and inserted into a template to create individualized reports. 

### <u>Graphical Data (Images)</u> 
* Save your graphs, charts, or other images in .jpeg or .png format. (e.g., NO2_image01.jpeg)
* When saving,  give each image file a unique, descriptive name. We highly recommend including the participant ID in the filename for easy identification (e.g., NO2_winteraverage_PID1.jpg, NO2_winteraverage_PID2.jpg)
* Group similar images into dedicated folders (e.g., a folder for "NO2 Graphs", another for "Health Charts"). This makes it much easier to manage file paths later.

## B. Compile Data into the Compilation Excel File  
The "Compilation Excel File" is the single source of truth for MCR. It consolidates all your individualized text, numerical, and image path data. This Excel file must contain three specific sheets, renamed exactly as follows:
* text_data
* image_data
* formatting

> _See Figure 2 for an example layout of the Compilation Excel File with the three sheets renamed on the bottom of the fram._

**Note:** If your reports do not include images, or do not require text formatting, you can leave the **image_data** or **formatting** sheets blank. MCR is designed to ignore absent or empty data in these sheets.

<img width="943" height="252" alt="f2" src="https://github.com/user-attachments/assets/a37078f7-6ea1-4227-a780-5a83d7993faa" />  
  
_Figure 2_

### <u>Sheet 1: text_data</u>  
This sheet holds all the individualized numerical and text results that MCR will insert into your template's placeholders.  
  
**Structure:** 
* **Each row = one participant's results.**   
* **Each column = individualized data** inserted into template placeholders.  
* **First Column:** The header for the first column must be some identifier for a participant ID (e.g., participant_id, ID, PID, etc), as the unique IDs will be used to name, and subsequently identify, the output report files.                                                                                                                              **Subsequent Columns:** Headers for all other columns must exactly match the text placeholders in your template (e.g., participant_name, average_score).
  
**Content:** To fill the text_data sheet, simply copy and paste your prepared participant data (text and numerical data) into this sheet.
  
**Flexibility:** The order of your columns does not need to match the order of placeholders in your report. A single column header (and its data) can be used to populate multiple identical placeholders within your template.

> See Figure 3 as an example of how to arrange individual participant results on the text_data sheet in the Compilation Excel file. 
<img width="830" height="179" alt="f3" src="https://github.com/user-attachments/assets/19df8536-6aae-4010-94c3-8a412186eca8" />
  
_Figure 3_  
  

### <u>Sheet 2: image_data</u> 
The Image_data sheet provides MCR with all the necessary information to locate, place, and size each individualized image in your reports.

**Required Headers:** Rename the first seven columns as:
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
**Tip for Placement:** To find these coordinates, you can temporarily insert a dummy image into your PowerPoint template, position it exactly where you want, and then check its "Format Picture" or "Size and Position" settings to find its Horizontal ("left") and Vertical ("top") positioning.
6. & 7. **height & width:** These values change the aspect ratio of your image, by defining the height and width of the image (in inches). Filling these column cells with “-1” will indicate to MCR that no changes are to be made on an image’s aspect ratio.
**Recommendation:** We strongly recommend saving your images at their desired size and aspect ratio before inserting them. You can insert a dummy impact into your template at the desired aspect ratio, and then check its "Format Picture" or "Size and Position" settings to find its Height and Width Size. Enter -1 to maintain the image's original dimensions and aspect ratio in the height and width columns of the image_data sheet to prevent distortion.

> See Figure 4 for an example of data arrangement in the image_data sheet.

<img width="941" height="255" alt="f4_img_data" src="https://github.com/user-attachments/assets/14abc8d5-5313-4822-9b7d-f13b0796b7f5" />
  
_Figure 4_


### <u>Sheet 3: formatting</u>
This sheet is used when you need to apply subscript or superscript formatting to specific parts of the text/numerical data inserted within your _**text_data**_ sheet. While MCR will insert data from the _text_data_ sheet to match the template's placeholder formatting, it cannot accommodate sub/superscripts. That is why we created a _formatting_, sheet, so that any text/numerical data in need of sub/superscript formatting can be done in the _text_data_ sheet by the _formatting_ sheet.  If no subscripting or superscripting is required, the formatting sheet can be left blank and this step can be ignored. 
* **When to Use:** Only necessary if you need sub/superscript formatting. If not, you can leave this sheet blank.

**Requirements for text_data Sheet:**
* The first step is to include any text or numerical data in need of superscript or subscript formatting in the "text_data" sheet. Any text data that is in need of superscript or subscript formatting on the "text_data" sheet must be encased by brackets (e.g., “{“ and “}” ), similar to how text placeholders are created in a template. Any text or numeric data encased by these brackets will signify to MCR that these data need replacing. Refer to the images above to see an example of inserted text data in need of subscript and superscript formatting in the "text_data" sheet (i.e., "{H2SO4}"). 

**Required Headers for formatting Sheet:**
1. text
2. type
3. start
4. length

**Column Details for formatting Sheet:**

1. **text**: Enter the exact bracketed text from your text_data sheet that needs formatting (e.g., H2SO4).
2. **type**: Specify "superscript" or "subscript" for the formatting.
3. **start**: A numerical value indicating the character position where the formatting should begin (starting from 1 for the first character, 2 for the second character, and so on).
4. **length**: A numerical value indicating how many characters, starting from the start position, should be formatted (e.g., 1 = one characters, 2 = two characters, and so on).

**Multiple Formats:** If a single text item needs multiple formatting changes (e.g., different parts subscripted, or both sub and superscript are needed), use multiple rows for that same text item, adjusting the type, start, and length columns for each specific format application. 

> See Figures 5 & 6 for an example how "m3" and "H2SO4" are formatted in the formatting sheet so that the bracketed words in the text_data sheet are replaced with "m<sup>3</sup>" and "H<sub>2</sub>SO<sub>4</sub>" for insertion into the template.

<img width="830" height="179" alt="f5" src="https://github.com/user-attachments/assets/431e4328-daad-43eb-b59a-1a14f522aba3" />
  
_Figure 5: bracketed words in the text_data sheet_  
  

<img width="970" height="283" alt="fig 6_fmt data" src="https://github.com/user-attachments/assets/7759b5ff-60d8-4e01-820a-ee4f8ebf3c23" />
  
_Figure 6: how "m3" and "H2SO4" are formatted in the formatting sheet_

### <u>Final Step</u>:
Save your Compilation excel document as an “.xlsx” file.
