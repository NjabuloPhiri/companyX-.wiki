# Chief Financial Officer Use Case (CFO)
## (CFO) Generate Invoice Use Case
**Description:** 
* Generates an invoice for a customer, either from transaction log or from scratch.

**Actor:** 
* Chief Financial Officer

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
    * Save invoice for later review [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#cfo-edit-invoice-use-case)
    * Queue invoice for print [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#cfo-print-email-use-case)
    * Email invoice to customer [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#cfo-email-invoice-use-case)
    
[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (CFO) Edit Invoice Use Case
**Description:** 
* The Chief Financial Officer edits an open invoice from a customer

**Actor:** 
* Chief Financial Officer

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to the edit invoice view
2. Selects customer who's invoice needs to be edited
3. Selects the appropriate invoice that needs to be edited
4. Update update from transaction log (If appropriate)
5. Adds/removes lines items from the invoice
6. Saves the invoice

* Can either:
  * Save invoice for later review
  * Queue invoice for print [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#cfo-print-email-use-case)
  * Email invoice to customer [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#cfo-email-invoice-use-case)
  
[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (CFO) Print Invoice Use Case

**Description:** 
* The Chief Financial Officer queues the invoice for printing.

**Actor:** 
* Chief Financial Officer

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
## (CFO) Email Invoice Use Case

**Description:** 
* The Chief Financial Officer emails completed invoices to customers

**Actor:** 
* Chief Financial Officer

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
## (CFO) Add new Billing Item
**Description:** 
* Chief Financial Officer adds a new billing item to the system

**Actor:** 
* Chief Financial Officer

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to Items view
2. Clicks new item
3. Fills in required information
4. Submits for approval

**Post-Condition:**
* Item is automatically approved.

[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (CFO) Edit Billing Item
**Description:** 
* Chief Financial Officer edits a billing item on the system

**Actor:** 
* Chief Financial Officer

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to item view
2. Selects the item, tha should be edited
3. Edits the item
4. Submits for approval

**Post-Condition:**
* Item changes is automatically approved. 

[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (CFO) Disable Billing Item
**Description:** 
* Chief Financial Officer disables a billing item from the system.

**Actor:** 
* Chief Financial Officer

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to item view
2. Selects item in question
3. Clicks disables
4. System verifies that user is sure by asking to enter password
5. Submits item to be disabled

**Post-Condition:**
* Item is disabled

[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## Approves Item Changes
**Description:** 
* Chief Financial Officer, review all changes being made to Billing Items.

**Actor:** 
* Chief Financial Officer

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to item view
2. Selects Approval Queue
3. Approves or rejects item changes

[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)