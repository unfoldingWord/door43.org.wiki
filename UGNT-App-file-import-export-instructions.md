The UGNT App uses multiple google sheets to support the textual criticism work. One file contains multiple manuscripts of a new testament book one verse per row. This is called the "Verses" tab or sheet. The verses sheet is unchanged by the app. Another file contains the UGNT manuscript, one word with its metadata per row. This is called the "Words" sheet. Verse level information is written to a *markup* file and the entire book is rendered in OSIS (XML) format with css to be viewed as an HTML document with a web browser.

 - To Import the first time:
1. fork and Clone Door43/UGNT repository to your pc. This will contain all your changes
1. Clone bspide/UGNT-App repository to your pc. This is a read only repo, you will not need to update it.
1. Register a "Google Drive" (Drive) account
1. Create a Folder on your Drive called "UGNT Text"
1. Upload the files in your repo's with extensions .csv and .xslx into the UGNT Text folder
1. Obtain a copy of the Google Sheet named "UGNT app sheet"
1. Open the workbook.
1. Click on the Form tab
1. Select a book in the BookName dropdown
1. Click the Translation->Import Verses function on the sheet menu bar
1. Select the similarly named file in the second BookName dropdown. 
1. Click the Translation -> Import Words function on the sheet menu bar.
1. If this is the first time this document has been edited then Click the Translation -> Init Words  function on the sheet menu bar.

- To Export the first time:
1. Click Translation -> Render  function on the sheet menu bar.
1. Change the version id on the Form Tab
1. Click the Translation -> Export   function on the sheet menu bar.
1. download the edited "UGNT Text" documents to your UGNT repo There should be words files of the form
1.1. <xx> <LAN> UGNT <ver>.csv, ( where: xx = collating sequence,  LAN = language and ver = version )
1.1. xx LAN UGNT ver-markup.csv and 
1.1. LAN.html  
1. git add each file
1. git commit the set of files
1 git pull
1. git push