# Getting Started: MCR Setup Overview
Before you can run MCR, you'll need to prepare three main components and ensure a quick technical setting is enabled.

The Three Key Components:
Using MCR involves bringing together three crucial elements:

The Template: This is your report's blueprint. It defines the layout, general information common to all participants, and designated spaces for personalized data. You'll create this in Microsoft Word or PowerPoint.
Participant Data: These are the unique numerical, text, and graphical results for each individual participant that MCR will insert into their report.
The Master Excel File: This central Excel workbook acts as MCR's command center. It holds all your participant-specific data (text, numbers, and image locations) in an organized format, ready for MCR to use.
Once these components are prepared, MCR will be ready to process them and generate your reports.

Initial Setup: Enable PowerPoint Object Library
If you plan to use PowerPoint templates (or if you encounter errors with any template type), you must enable the "Microsoft PowerPoint 16.0 Object Library" within Excel's VBA editor. This allows MCR to interact with PowerPoint files.




"MCR sequentially inserts participants' numerical, text, and graphical results into a report-back template and saves an individual report for each participant. MCR is composed of a macro-enabled Microsoft Excel workbook that contains scripts written in Microsoft Visual Basic for Applications (VBA).

There are typically three components involved in using MCR to compile individualized reports. The first component is the template, which contains the layout and general text for each page of the report. The second component is producing individualized participant results, which can include numerical, text, and/or graphical data. The third component is producing a “Master” Excel workbook, which acts as the container for all participant results. Once these three components are complete, MCR is ready to be used.

For MCR to work, you need to enable the following: Developer | VB | Tools | References | Microsoft Powerpoint 16.0 Object Library"