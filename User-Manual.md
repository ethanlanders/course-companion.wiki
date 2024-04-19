**Authors**: Zachery Elledge, Ethan Landers, Alexji Gaston, Ivy Garrenton, Andrew Ruetzel, Vladislav Voscanean, Jonathan Kastelan

# Install Necessary Packages
PyQt5 and Panndoc must be installed on the system to run Course Companion.

1.) PyQt5

To check if PyQt5 is installed run:

	pip show pyqt5

If installed, a version report beginning with:

	Name: PyQt5
	Version: 5.15.1

Will be output. 

If PyQt5 is not found, install using:

	Pip install pyqt5

2.) Panndoc

Ensure that Pandoc is installed on the system.
If Pandoc is not found, it can be installed using the instructions [here](https://pandoc.org/installing.html)

# Run Software

1. To start the software, bring up the command line or a terminal. Navigate to the Course Companion directory and then input the following command: 

* For Windows10 “py main.py”. 
![image](https://github.com/ethanlanders/TeamGoldCS411W/assets/95107149/b91fd657-9007-42ab-89c8-fa894e89d57c)
* For MacOS/Linux use “python main.py”

2. Click “Select and Analyze” button 

![select_and_analyze](https://github.com/ethanlanders/TeamGoldCS411W/assets/104356751/878942ad-cc98-4c0c-9d33-0f092d71d9fb)
* A file manager window will appear. Select a file you wish to analyze
* Valid files must be one of the following file types: markdown (.md), text (.txt), Microsoft Word document (.docx) and Hypertext Markup Language (.html)

3. View the analysis report to see how the document was analyzed. 
* After analyzing at least one file, the software saves the report to a newly created repository. @Alexji

4. A report will automatically be saved into the /repositories folder. To save a copy, click the “Save Report” button, and enter desired report name when prompted. 

5. View archives of previous documents that were scanned via the “View Report History” button.

![view_report_history](https://github.com/ethanlanders/TeamGoldCS411W/assets/104356751/953a64ef-6774-4667-a1f2-aaaaa8e6030b)


6. Pull up a new report before closing the software:
* Click “Select and Analyze” again to bring up the file manager.
* Select the file to open
* View the analysis report
* To close Course Companion, click the X button on the right side of the window on Windows or the red button in the top left corner of MacOS window.