_This tutorial is linked to the file "Swift Data Analysis.ipynb" in the folder /2024/Swift_

Created by: Andreas B <br>
Date: 17th of July 2024 (Last Revision: 13th of August 2024) <br>
Version: 1.1 <br>
Purpose: Batch analysis of Swift data exported as csv. <br>
Description: Select a folder to plot a combined histogram of the files provided <br>

### Structure of Notebook
* First, run the two cells in the _1 Stetup_ section to initialize the modules. There are two main errors that could happen:
    - Does Python ouputs an "ModuleNotFoundError"? Please refer to the [Introduction](Kurzanleitung-Jupyter-Notebooks) to Jupyter Notebooks (currently in German only)
    - Is there an error with the second cell? This may me due to running the notebook headless, for example in a browser. Try a different machine
* To load data, use the frist cell in the _2 Analysis_ section (starting with _def ReadData(path): ..._ and select a folder containg csv files
* To plot the data, run the cell below. It should look like this: 
    - ![grafik](https://github.com/user-attachments/assets/0fa64f4c-5d23-4bcf-8c31-2269da8688f0)

***
### Demo data
For demonstration, there are two example files in the subfolder _demo/swift demo data_.