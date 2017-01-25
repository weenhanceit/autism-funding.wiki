#Overview
This page provides an overview of the process of matching Invoices to Cf0925s. 

##Invoice
The Invoice model is used in the application to save data associated with invoices received by the user.  Invoices will be entered and the application will attempt to match the invoices to the Cf0925 records.  Any invoice may match 0, 1 or more Cf0925 records.
###Complete
An invoice is only included in any user reports/summaries, when it is considered 'complete'.  An invoice is considered complete when all of the following statements is true:
- the invoice_from field is not blank (note: in the present implementation this is the service_provider_name).  This field is considered blank if it is nil, a zero length string or consists only of spaces.
- the invoice_amount field is not nil and contains a number greater than 0
- all dates (invoice_date, service_end, service_start) that are not nil must be considered valid (see below)
- Of the three dates in the Invoice model  (invoice_date, service_end, service_start), at least one date must be specified
- if both the service_start and the service_end date are specifed, the service_end date must be the same, or newer as the service_start.

An invoice that is complete, or, if it is not complete - but only missing the invoice_amount, is considered a matchable invoice.  Matchable invoices are matched against all Cf0925 records for the same funded child.  
##Cf0925
The Cf0925 model is used in the application to save data associated with the Request To Pay (RTP) form.
The RTP form has two sections, Part A and Part B.  Part A is used to define a Service Provider and/or Agency, the service date range and the total amount of funding approved for the services.   Part B is used to define a Supplier and up to 3 items and amounts that may be approved for funding.  If Part B is filled out, the application deals with the sum of the 3 items.
###Printable
The application checks all RTPs to determine if they have all required information.  If all required information is entered, the RTP is consider to be Printable - and it will be included in matching and summary reports.  When editing a RTP that is Printable, the user will be presented with a Print Button which will allow the RTP to be printed and then submitted to the government for approval.
To be Printable, an RTP must have Part A completed, Part B completed or both Part A and B completed.
##Valid Dates
There are 3 date fields in the Invoice model. The Rails environment will ensure data entered for these fields must correspond to a valid date and these will be saved in the underlying database upon entry.
It may be of value to apply further checks on dates entered by the user.  The reason would be to help the user guard against unnoticed typos, for example, a mistyped year could cause assignment of the Invoice to an unexpected Fiscal Year.  Further validation checks will not be included in the MVP release - but some validation may be included in future releases.

- any date must not be further in in the future (date of check) than that funded child's 18th Fiscal Year.
- any date must not be earlier than the funded child's date of birth.

Care should always be taken when implementing such validations.  There may be circumstance where a user which to enter data that is outside the range anticipated by the developers, but, to the user, is a perfectly valid data requirement.

##Matching 
###Matching Process

Once complete, an invoice may be matched against Cf0925 records. Since there may be 1, 2 or 3 dates specified in a completed invoice, and the Cf0925 may specify the possible invoicer in three different fields, the following table tries to describe how to match for the possible scenarios (note this table assumes all dates are valid and invoice is complete).
###Part A Match
An invoice record will match a Cf0925 record if
* The Invoice is matchable AND the Cf0925 is printable

**AND**
* Cf0925#service_provider_name == Invoice#invoice_from OR Cf0925#agency_name == Invoice#invoice_from

**AND**
* Given the invoice dates are provided as in columns 1 to 3 of the following table, the **Match If** column is true:


|**Invoice
 Date**|**service_start**|**service_end**|**Match If**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|dd|ee|
|don't care|nil|date3|(service_provider_service_start..service_provider_service_end).includes?(date3..date3)|
|don't care|date2|nil|(service_provider_service_start..service_provider_service_end).includes?(date2..date2)|
|don't care|date2|date3|(service_provider_service_start..service_provider_service_end).includes?(date2..date3)|
|date1|nil|nil|(service_provider_service_start..service_provider_service_end).includes?(date1..date1) [I think this is questionable.]|
|date1|don't care|don't care|rtp.fiscal_year.includes?(date1) [but how do we calculate the fiscal year of the rtp?]|
|nil|date2|nil|rtp.fiscal_year.includes?(date2)[I would question whether this and the next two are right.]|
|nil|date2|date3|rtp.fiscal_year.includes?(date2..date3)|
|nil|nil|date3|rtp.fiscal_year.includes?(date3)|

###Part B Match
An invoice record will match a Cf0925 record if
* The Invoice is matchable AND the Cf0925 is printable

**AND**
* Cf0925#supplier_name == Invoice#invoice_from

**AND**
* Given the invoice dates are provided as in columns 1 to 3 of the following table, the **Match If** column is true:


|**invoice.invoice_date**|**invoice.service_start**|**invoice.service_end**|**Match If**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|don't care|nil|date3|(service_provider_service_start..service_provider_service_end).includes?(date3..date3)|
|don't care|date2|nil|(service_provider_service_start..service_provider_service_end).includes?(date2..date2)|
|don't care|date2|date3|(service_provider_service_start..service_provider_service_end).includes?(date2..date3)|
|date1|nil|nil|(service_provider_service_start..service_provider_service_end).includes?(date1..date1) [I think this is questionable.]|
|date1|don't care|don't care|rtp.fiscal_year.includes?(date1) [but how do we calculate the fiscal year of the rtp?]|
|nil|date2|nil|rtp.fiscal_year.includes?(date2)[I would question whether this and the next two are right.]|
|nil|date2|date3|rtp.fiscal_year.includes?(date2..date3)|
|nil|nil|date3|rtp.fiscal_year.includes?(date3)|
|No idea what's right here|

##date_of_invoice
[What is this for?]
Normally, this is the invoice date, but may be derived from other dates if the invoice date is missing.  (Note this table assumes all dates are valid and invoice is complete)

|**invoice_date**|**service_start**|**service_end**|**date_of_invoice**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|nil|don't care|date3|date3|
|nil|date2|nil|date2|
|date1|don't care|don't care|date1|
