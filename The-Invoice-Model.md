The Invoice model is used in the application to save data associated with invoices received by the user.  Invoices will be entered and the application will attempt to match the invoices to the Cf0925 records.  Any invoice may match 0, 1 or more Cf0925 records.
##Complete
An invoice is only included in any user reports/summaries, and, it is only matched to invoices when it is considered 'complete'.  An invoice is considered complete when the following is true:
- the invoice_from field is not blank (note: in the present implementation this is the service_provider_name).  This field is considered blank if it is nil, a zero length string or consists only of spaces.
- the invoice_amount field is not nil and contains a number greater than 0
- all dates (invoice_date, service_end, service_start) that are not nil must be considered valid (see below)
- at least one date must be specified

##Valid Dates
[Why are you trying to achieve with all these rules around dates?]
There are 3 date fields in the Invoice model. The Rails environment will ensure data entered for these fields must correspond to a valid date and these will be saved in the underlying database upon entry.  The application will impose further checks on the date fields to ensure that they are valid from the perspective of considering the invoice complete.
- all dates must not be in the future (date of check) and may not be older than 1 Jan 2000. [Is there anything special about the date?]
- if present, the **invoice date** must be newer or as new as any other date provided
- if present, the **service_start** must be older or as old as any other date
- if present, the **service_end** must be the same, or newer as the service_start - if service_start is provided. It must also be the same or older as the invoice_date, if the invoice date is provided.

[I think the rest of this is related to matching, more than to the invoice. I have some changes/comments below.]
##Matching 
Once complete, an invoice may be matched against Cf0925 records. Since there may be 1, 2 or 3 dates specified in a completed invoice, and the Cf0925 may specify the possible invoicer in three different fields, the following table tries to describe how to match for the possible scenarios (note this table assumes all dates are valid and invoice is complete).

|**Cf0925#service_provider_name == Invoice#invoice_from or Cf0925#agency_name == Invoice#invoice_from**|**Cf0925#supplier_name == Invoice#invoice_from**|**invoice_date**|**service_start**|**service_end**|**Match If**|
|:--:|:--:|:--------------:|:---------------:|:-------------:|:---------------:|
|yes|no|don't care|nil|date3|(service_provider_service_start..service_provider_service_end).includes?(date3..date3)|
|yes|no|don't care|date2|nil|(service_provider_service_start..service_provider_service_end).includes?(date2..date2)|
|yes|no|don't care|date2|date3|(service_provider_service_start..service_provider_service_end).includes?(date2..date3)|
|yes|no|date1|nil|nil|(service_provider_service_start..service_provider_service_end).includes?(date1..date1) [I think this is questionable.]|
|no|yes|date1|don't care|don't care|rtp.fiscal_year.includes?(date1) [but how do we calculate the fiscal year of the rtp?]|
|no|yes|nil|date2|nil|rtp.fiscal_year.includes?(date2)[I would question whether this and the next two are right.]|
|no|yes|nil|date2|date3|rtp.fiscal_year.includes?(date2..date3)|
|no|yes|nil|nil|date3|rtp.fiscal_year.includes?(date3)|
|yes|yes|No idea what's right here|

##date_of_invoice
[What is this for?]
Normally, this is the invoice date, but may be derived from other dates if the invoice date is missing.  (Note this table assumes all dates are valid and invoice is complete)

|**invoice_date**|**service_start**|**service_end**|**date_of_invoice**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|nil|don't care|date3|date3|
|nil|date2|nil|date2|
|date1|don't care|don't care|date1|
