# TDS-TCS-Challan-Details-Extractor
A Streamlit app that reads TDS/TCS challan receipt PDFs and exports the details to Excel.

Features
Upload one or more challan PDFs
Reads every page marked "Challan Receipt"
Optional PAN and Name columns
Preview on screen and download as a formatted Excel file
Columns extracted

Date of Deposit, BSR Code, Challan No., Major Head, Minor Head, Code, Tax, Surcharge, Cess, Interest, Penalty, Fee under section 234E, Total (plus PAN and Name, if selected)

Choose whether to include PAN and Name.
If yes, choose the mode: same PAN or different PAN.
Upload the PDF files and click Process Challans.
Click Download Excel Report.

PAN and Name
The PAN is read from the challan text. If it is not found there, it is taken from the file name, for example ABCDE1234F Sample Traders.pdf.

Limitations
Needs text-based PDFs. Scanned or image PDFs are not supported (no OCR).
Extraction depends on the challan layout, so other formats may give blank values.
Extracting different PANs from a single file is not yet available.
