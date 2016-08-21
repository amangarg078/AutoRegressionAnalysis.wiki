Welcome to the AutoRegressionAnalysis wiki!

Let's get started with the setup.

To run the regression results application, we need to install a couple of things first.  

    1. Install Python 2.7.  
    2. Once Python is installed, Copy the "Regan" folder on your local drive.  
    3. Run the "setup.py" file which is present in the App folder just copied. To do so, open command prompt in the location in which the file is present (or use "cd c:\Regan") and run the command: "python setup.py".  
    4. Now install the OpenCV on your system. The setup can be found at: "https://sourceforge.net/projects/opencvlibrary/"
    5. After the installation is complete, navigate to the folder in which opencv is installed. Now go to "opencv\build\python\2.7\x86" folder. 
    For example, the location will look like: "C:\Users\A.Garg\Downloads\opncv\opencv\build\python\2.7\x86".
    Now Copy cv2.pyd to C:\Python27\Lib\site-packages.  

Your system is now fully setup to run the application. Yes these are too many steps, but they will reduce your time in regression analysis.  

To run the application, perform the following steps:
   
    1. Open command prompt.  
    2. Navigate to the App folder by "cd C:\Regan"  
    3. Execute: "python compare.py <Path to the Regression Results> <Name of the Regression analysis file>"  
    4. Voila, the script will start running and you will get the updated excel file.  
The script will also generate console outputs which can be used to see the progress of the execution.  


 
 
Just one more thing (most important actually): 
 
    1. Generate the tableau report of the failures and copy the Suite Name, Test Case Name and the Error (as we do before distributing the regression results for analysis) and just insert a row at the top which can be used to store the location of the regression results.  
    2. So the excel file containing the results has the test suites starting from the THIRD ROW.  
    3. SAVE the excel file in the folder where regression results are present.  

Refer to the Results folder to get an idea about the structure of the folder and the excel file. 
That's all folks.