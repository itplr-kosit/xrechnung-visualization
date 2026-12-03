# Guide for Visual Testing

## Embedded Documents
For testing embedded documents' features, use
* `embedded-documents-bt-125_ubl.xml`
* `embedded-documents-with-newline-and-whitespace_ubl.xml`
* `01.15`

Expectation:
* HTML: should work across all browsers
* PDF: default configuration should work:
  * with Adobe Professional 2017
  * with PDF-XChange Viewer 2.5
  * but not in browsers at all 

## Scheme Identifier for various BTs
* `maxRechnung_ubl.xml`
* `maxRechnung_creditnote.xml`

## "Project reference" (BT-11) in UBL Creditnote
* `maxRechnung_creditnote.xml`

## Direct Debit (BG-19)

* `direct-debit-bt-90-seller_ubl.xml` (BT-29 and BT-60 with @schemeID)
* `direct-debit-bt-90-payee_ubl.xml` (BT-29 and BT-60 without @schemeID)
* `direct-debit-bt-90-seller_creditnote.xml` (BT-29 and BT-60 with @schemeID)
* `direct-debit-bt-90-payee_creditnote.xml` (BT-29 and BT-60 without @schemeID)

## Item Attributes (BG-32)
* `itemAttributes_ubl.xml`

## Dates
* `wrong-date-with-text-uncefact.xml`
* `wrong-date-with-zeros-uncefact.xml`

Expectation: 
* fields should contain "no date defined" or similar
* all others should show YYYY-MM-DD without timezone

## Invoice Notes (BG-1)
* `included-notes-bg-1-uncefact.xml` (includes 61 Invoice Notes)

Expectation:
* visualization does not break after 35 Invoice Notes
* all 61 Invoice Notes should be visualized correctly

## Sub Invoice Lines (BG-DEX-01 and subsequent BG-DEX)
* `sub-invoice-lines_ubl.xml`
* `sub-invoice-lines-deep-nesting_ubl.xml`

Expectation:
* sub invoice lines 11 and 111 contain elements in HTML and PDF
* HTML hover-over shows correct IDs for sub invoice line BGs

## Additional Supporting Documents
* `additional-supporting-documents-xss_ubl.xml`
* `additional-supporting-documents-pdfxss_ubl.xml`
* `test-bt-124-xss_ubl.xml`

Expectation:
* Browser dialog should not open when klicking button "Öffnen"/"Open" to access attached documents