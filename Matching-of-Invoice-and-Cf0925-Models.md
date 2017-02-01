#Overview
This page provides an overview of the process of matching Invoices to Cf0925s. 

##Invoice
The Invoice model is used in the application to save data associated with invoices received by the user.  Invoices will be entered and the application will attempt to match the invoices to the Cf0925 records.  Any invoice may match 0, 1 or more Cf0925 records.
###Complete
An invoice is only included in any user reports/summaries, when it is considered 'complete'.  An invoice is considered complete when all of the following statements is true:
- the invoice_from field is not blank.  This field is considered blank if it is nil, a zero length string or consists only of spaces.
- the invoice_amount field is not nil and contains a number greater than 0
- all dates (invoice_date, service_end, service_start) that are not nil must be considered valid (see below)
- Of the three dates in the Invoice model  (invoice_date, service_end, service_start), at least one date must be specified
- if both the service_start and the service_end date are specifed, the service_end date must be the same, or newer as the service_start AND the funded child's fiscal year for the service_start and the service_end must be the same.

An invoice that is complete, or, if it is not complete - but only missing the invoice_amount, is considered a matchable invoice.  Matchable invoices are matched against all Cf0925 records for the same funded child.  
##Cf0925
The Cf0925 model is used in the application to save data associated with the Request To Pay (RTP) form.
The RTP form has two sections, Part A and Part B.  Part A is used to define a Service Provider and/or Agency, the service date range and the total amount of funding approved for the services.   Part B is used to define a Supplier and up to 3 items and amounts that may be approved for funding.  If Part B is filled out, the application deals with the sum of the 3 items.
###Printable
The application checks all RTPs to determine if they have all required information.  If all required information is entered, the RTP is considered to be Printable - and it will be included in matching and summary reports.  When editing a RTP that is Printable, the user will be presented with a Print Button which will allow the RTP to be printed and then submitted to the government for approval.

This Wiki does not define all the attributes that must be present for a Cf0925 to be considered printable.  Note that to be Printable, an RTP must have Part A completed, Part B completed or both Part A and B completed.

##Valid Dates
There are 3 date fields in the Invoice model. The Rails environment will ensure data entered for these fields must correspond to a valid date and these will be saved in the underlying database upon entry.
It may be of value to apply further checks on dates entered by the user.  The reason would be to help the user guard against unnoticed typos.  For example, a mistyped year could cause assignment of the Invoice to an unexpected Fiscal Year.  Further validation checks will not be included in the MVP release - but some validation may be included in future releases.  Some possible future validation checks on dates could be:

- any date must not be further in in the future (date of check) than that funded child's 18th Fiscal Year.
- any date must not be earlier than the funded child's date of birth.

Care should always be taken when implementing such validations.  There may be circumstance where a user wishes to enter data that is outside the range anticipated by the developers, but, to the user, is a perfectly valid data requirement.

##Matching 
###Matching Process

Once complete, an invoice may be matched against Cf0925 records. Since there may be 1, 2 or 3 dates specified in a completed invoice, and the Cf0925 may specify the possible invoicer in three different fields, the following table tries to describe how to match for the possible scenarios (note this table assumes all dates are valid and invoice is complete).

###Part A Match
An invoice record will match a Cf0925 record if
* The Invoice is matchable AND the Cf0925 is printable

**AND**
* Cf0925#service_provider_name == Invoice#invoice_from OR Cf0925#agency_name == Invoice#invoice_from

**AND**
* For the given values of the attributes of Invoice in columns 1-3 of the following table, the **Match If** column is true:


|**invoice_date**|**service_start**|**service_end**|**Match If**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|**Invoice**|**Invoice**|**Invoice**|**Cf0925**|
|d/c|nil|date3|(service_provider_service_start..service_provider_service_end).includes?(date3..date3)|
|d/c|date2|nil|(service_provider_service_start..service_provider_service_end).includes?(date2..date2)|
|d/c|date2|date3|(service_provider_service_start..service_provider_service_end).includes?(date2..date3)|
|date1|nil|nil|**[??]**  (service_provider_service_start..service_provider_service_end).includes?(date1..date1)|

Notes on above table:
* A value of d/c means "don't care".  When a value is "don't care', this means it is not used to determine if there is a match - therefore, it may have any value.
* if the **Match If** column is proceeded by **[??]**  - this means that there have been some questions raised on whether this is a correct matching criteria.

###Part B Match
An invoice record will match a Cf0925 record if
* The Invoice is matchable AND the Cf0925 is printable

**AND**
* Cf0925#supplier_name == Invoice#invoice_from

**AND**
* For the given values of the attributes of Invoice in columns 1-3 of the following table, the **Match If** column is true:


|**invoice_date**|**service_start**|**service_end**|**Match If**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|**Invoice**|**Invoice**|**Invoice**|**Cf0925**|
|date1|d/c|d/c|rtp.fiscal_year.includes?(date1)0|
|nil|nil|date3|**[??]**  rtp.fiscal_year.includes?(date3)|
|nil|date2|nil|**[??]**  rtp.fiscal_year.includes?(date2)|
|nil|date2|date3|**[??]**  rtp.fiscal_year.includes?(date2..date3)|

Notes on above table:
* The above assumes that we determine a way of calculating the fiscal_year of the Cf0925.  This become problematic if only Part B is filled out, as there are presently no date fields in this section.  It has been suggested, but not finalized, that we add a fiscal year drop down to the edit Cf0925 page.
* A value of d/c means "don't care".  When a value is "don't care', this means it is not used to determine if there is a match - therefore, it may have any value.
* if the **Match If** column is proceeded by **[??]**  - this means that there have been some questions raised on whether this is a correct matching criteria.

###An Invoice May Match Both Part A and Part B of a Cf0925
It should be noted that any invoice may not match any Cf0925s, it may match Part A of a Cf0925, it may match Part B of a Cf0925 or it may match both Part A and Part B of a Cf0925.
In the case where an Invoice matches both Part A and Part B of a Cf0925, the user will be presented with both matches.