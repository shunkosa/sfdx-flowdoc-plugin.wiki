# Approach to generate the document
First, the plugin converts the given metadata to human-traceable format JSON. Then, it generates the document:
* (pdf) using `pdfMake`
* (doc) using `docx.js`