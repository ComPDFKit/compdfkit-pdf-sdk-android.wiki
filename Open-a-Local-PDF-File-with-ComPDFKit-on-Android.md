`CPDFDocument document = new CPDFDocument(context);`
<br/>
`// Open document`
<br/>
`CPDFDocument.PDFDocumentError error = document.open(pdfUri);`
<br/>
`if (error == CPDFDocument.PDFDocumentError.PDFDocumentErrorPassword) {`
<br/>
 `// The document is encrypted and requires a password to open.`
<br/>
 `error = document.open(pdfUri, "password");`
<br/>
`}`
<br/>
`if (error == CPDFDocument.PDFDocumentError.PDFDocumentErrorSuccess) {`
<br/>
 `// The document is opened successfully and data can be parsed and manipulated.`
<br/>
`} else {`
<br/>
 `//The PDF file is failed to open. You can refer to the API file for specific error messages.`
<br/>
`}`
<br/>
`//Check if the document has been repaired during the opening process.`
<br/>
`if (document.hasRepaired()) {`
<br/>
 `//The repaired document needs to be saved first and then opened, otherwise any edits or modifications made to the repaired document cannot be saved.`
<br/>
 `//Perform a save operation`
<br/>
`...`
<br/>
`}`