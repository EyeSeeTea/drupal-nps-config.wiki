## Overview

The platform is hosted on a Linux/Nginx Server and Drupal as Content Manager System. It is using https through Certbot.

## Theme

We are using a Bootstrap theme (Bootstrap 8.x-3.25), customizing the styles through additional CSS.

## Accessibility

We are using "All in One Accessibility" module to offer additional accessibility options. 

## Substance Records

### Bulk Records Creation

We have created a script to convert the data stored in the Excel Database into a CSV and to retrieve the PDFs linked. The code script can be found in this repository. 

To create the substance records from the CSV we are using Feeds module (https://www.drupal.org/project/feeds). Once created, they can be updated through the same way. Steps: 

1. Clone the code repository. 
2. Copy the Excel database to the folder containing the script. 
3. Run the script: "./make_csv.py ECDD1950_Substances\ considered\ \(2023_03_24\ TLR\).csv". A file called "substances.csv" will be generated. 
4. Go to "Content > Feed > Edit" (https://ecddrepository.org/feed/2/edit?destination=/en/admin/content/feed), remove the "substances.csv" file and upload the new one obtained after running the script. 

### Editing Records

You can access a list of all the records at https://ecddrepository.org/en/admin/content?title=&type=substance_record&status=All&langcode=All
To further edit any substance record, you can just click "edit" on the record you wish to edit. **Important**: these changes will be overridden when uploading a new "substances.csv" file (*to discuss*)

## Search 

We have used some OCR tools to convert to text scanned PDFs (gscan2pdf and tesseract-ocr) so the whole text is searchable. 

We are using the module "search api attachments" and then the display it is configured through 2 different views, one for records and another one for pdfs. 


## FAQs

## Feedback Form

During beta testing, users can fill in this form (https://docs.google.com/forms/d/e/1FAIpQLScVlKDzNHBzVByw29Vu5BsVx5fjoNZmdNs8E9Sa3xODT7IBfQ/viewform?vc=0&c=0&w=1&flr=0) to help us with their feedback.