# RPA-13-Invoice-Processing-automation-using-OCR
##### NAME:ZAFREEN J
##### REGISTER NUMBER:212223040252
## AIM:
To automate the extraction of key information (Invoice Number, Date, and Total Amount) from a scanned invoice PDF using OCR technology in UiPath and store the extracted data into an Excel file.

## ALGORITHM:
Step 1:
Prepare the Project Create a new project in UiPath Studio called InvoiceOCRBot. Place your Invoice PDF in the project folder for easy access.

Step 2:
Read the Invoice using OCR Use the Read PDF with OCR activity (from UiPath.PDF.Activities). Set the file path to your invoice PDF. Use Tesseract OCR or Microsoft OCR engine. Output: ocrText (String variable)

Step 3:
Extract Data Using Regex Use Assign activities to extract data: invoiceNumber = System.Text.RegularExpressions.Regex.Match(ocrText, "Invoice Number:\s").Groups(1).Value invoiceDate = System.Text.RegularExpressions.Regex.Match(ocrText, "Date:\s").Groups(1).Value totalAmount = System.Text.RegularExpressions.Regex.Match(ocrText, "Total Amount[:\s]*([\d,]+.\d{2})").Groups(1).Value

Step 4:
Create and Write to Excel Use a Build Data Table activity to create a table with columns: Invoice Number, Date, Total Amount Use Add Data Row to insert extracted values. Use Write Range activity to save the data to Invoice.xlsx.

Step 5:
Run and Verify Run the bot. Open the Invoice.xlsx file to check if the data is entered correctly.

## DESIGN WORKFLOW:

<img width="1004" height="636" alt="image" src="https://github.com/user-attachments/assets/dce2be1c-aa71-4f0a-a31a-e8625f1bbf46" />

<img width="1007" height="605" alt="image" src="https://github.com/user-attachments/assets/849348cf-405d-4481-9c59-3c8ae39092bf" />


<img width="993" height="637" alt="image" src="https://github.com/user-attachments/assets/5e6e8bea-7b3c-4b94-905c-e5c588ec68b6" />

## OUTPUT:
<img width="859" height="390" alt="image" src="https://github.com/user-attachments/assets/9caea9ae-aaba-47b1-8772-f95739f99195" />


## RESULT:
Automate the extraction of key information (Invoice Number, Date, and Total Amount) from a scanned invoice PDF using OCR technology in UiPath and store the extracted data into an Excel file is implemented successfully.
