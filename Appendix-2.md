### Tip For Image Placement 
 
1. **Open Your Template:** Open your MCR template (.pptx file) in Microsoft PowerPoint.  

1. **Navigate to the Desired Slide:** Go to the specific slide within your template where you intend to insert an individualized image.  

1. **Insert a Dummy Image:** Insert any temporary image (e.g., a simple square, a placeholder graphic, or even a small photo). This image is just for positioning; it doesn't need to be the final image.  

1. **Position and Size the Dummy Image:** Drag and resize the dummy image until it is in the exact spot and at the exact size you desire for your final report image. Take your time to get this right, as these dimensions will be applied to all individualized images for this spot.  

1. **Access Size & Position Settings:** With the dummy image still selected, right-click on it and choose Size and Position from the context menu. Alternatively, with the image selected, go to the Picture Format tab in the ribbon. In the Size group (far right), click the small diagonal arrow (dialog box launcher) in the bottom-right corner to open the "Format Picture" sidebar.  

1. **Extract the Dimensions:** In the "Format Picture" sidebar:
* **For left and top (Position):** Click on the Position icon (usually a square icon with an arrow in the bottom right corner). Record the value for the Horizontal position (this is your left value). Record the value for the Vertical position (this is your top value).
* **For height and width (Size):** Click on the Size icon (usually a square icon). Record the value for Height. Record the value for Width.  
  


> (Optional but recommended): Uncheck "Lock aspect ratio" and "Relative to original picture size" temporarily if they are checked, just to ensure you are getting absolute height and width in points. You can re-check them after.
7. **Record the Values in image_data Sheet:** Carefully copy these four values (top, left, height, width) into the corresponding columns for that specific image placement in your image_data sheet of the MCR Data File.  

8. **Repeat for All Unique Image Placements:** Delete the dummy image from the current slide. Repeat this entire process (Steps 2-7) for every unique image placement you need across all slides in your template. For example, if you have three different image locations on a single slide, you'll need to go through this process three times for that slide.

***
**Important Considerations and Tips:**
* ***Units (Reiteration):** Always ensure you are reading and inputting values in Points (pt). Inconsistencies here will lead to incorrect image placement.
* **Precision:** Record values with at least one or two decimal places for accuracy.
* **Template Specificity:** These values are unique to your specific template and how you've designed your slides. If you change your template layout, you'll likely need to re-measure.
* **Pre-sizing Images (Recommended):** As mentioned in the main "Image_data" section, it's generally best to save your individualized images at their desired final size and aspect ratio before MCR inserts them. If you do this, you can enter -1 in the height and width columns of your image_data sheet. MCR will then insert the image at its original file dimensions, maintaining its aspect ratio. This simplifies the process and avoids potential distortion.
* **Trial and Error:** It's a good idea to run MCR with just one or two reports initially to quickly check if your image placements are correct before generating all reports.