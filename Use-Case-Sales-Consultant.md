# Sales Consultant Use Case (SC)
## Generate Invoice Use Case

**Description:** 
* Generates an invoice for a customer, either from transaction log or from scratch.

**Actor:** 
* Sales Consultant

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Go to generate invoice view
2. Select customer
3. Click generate from transaction Log, or if not click, invoice created from scratch
4. Add additional items (If appropriate)
5. Save invoice

**Post-Condition:**
* Can either:
  * Save invoice for later review [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#sc-edit-invoice-use-case)
  * Queue invoice for print [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#sc-print-email-use-case)
  * Email invoice to customer [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#sc-email-invoice-use-case)
  
[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (SC) Edit Invoice Use Case

**Description:** 
* The sales consultant edits an open invoice of a customer

**Actor:** 
* Sales Consultant

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to the edit invoice view
2. Selects customer who's invoice needs to be edited
3. Selects the appropriate invoice that needs to be edited
4. Update update from transaction log (If appropriate)
5. Adds/removes lines items from the invoice
6. Saves the invoice

**Post-Condition:**
* Can either:
  * Save invoice for later review
  * Queue invoice for print [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#sc-print-email-use-case)
  * Email invoice to customer [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#sc-email-invoice-use-case)
  
[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (SC) Print Email Use Case

**Description:** 
* Sales consultant queues the invoice for printing.

**Actor:** 
* Sales Consultant

**Pre-Condition:**	
* Actor authenticates
* Invoice has been generated or Invoice has been edited
* Customer needs to have a postal address registered on the system.

**Flow of Events:**
1. Actor clicks the print button
2. System queues the invoice for print

**Post-Condition:**
* Invoice is now locked, can only be viewed, no edits are allowed

[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (SC) Email Invoice Use Case

**Description:** 
* The Sales consultant emails completed invoices to customers

**Actor:** 
* Sales Consultant

**Pre-Condition:**	
* Actor authenticates
* Invoice has been generated or Invoice has been edited
* Customer needs to have an email registered on the system.

**Flow of Events:**
1. Actor clicks the email button
2. System sends invoice to customer, with company letter head.

**Post-Condition:**
* Invoice is now locked, can only be viewed, no edits are allowed

[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)