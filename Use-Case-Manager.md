# Manager Use Case (M)
## (M) Generate Invoice Use Case
**Description:** 
* Generates an invoice for a customer, either from transaction log or from scratch.

**Actor:** 
* Manager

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
    * Save invoice for later review [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#m-edit-invoice-use-case)
    * Queue invoice for print [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#m-print-email-use-case)
    * Email invoice to customer [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#m-email-invoice-use-case)
      
[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (M) Edit Invoice Use Case
**Description:** 
* The manager edits an open invoice from a customer

**Actor:** 
* Manager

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
  * Queue invoice for print [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#m-print-email-use-case)
  * Email invoice to customer [See Here](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Cases#m-email-invoice-use-case)
  
[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (M) Print Invoice Use Case

**Description:** 
* The manager queues the invoice for printing.

**Actor:** 
* Manager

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
## (M) Email Invoice Use Case

**Description:** 
* The manager emails completed invoices to customers

**Actor:** 
* Manager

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
## (M) Add new Billing Item
**Description:** 
* Manager adds a new billing item to the system

**Actor:** 
* Manager

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to Items view
2. Clicks new item
3. Fills in required information
4. Submits for approval

**Post-Condition:**
* Item is in queue awaiting for approval 

[Back to Index](https://github.comNjabuloPhiri/companyX-/wiki/Use-Case)
## (M) Edit Billing Item
**Description:** 
* Manager edits a billing item on the system

**Actor:** 
* Manager

**Pre-Condition:**	
* Actor authenticates

**Flow of Events:**
1. Goes to item view
2. Selects the item, tha should be edited
3. Edits the item
4. Submits for approval

**Post-Condition:**
* Item is in queue awaiting for approval 

[Back to Index](https://github.com/NjabuloPhiri/companyX-/wiki/Use-Case)
## (M) Disable Billing Item
**Description:** 
* Manager disables a billing item from the system.

**Actor:** 
* Manager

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