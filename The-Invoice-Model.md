The Invoice model is used in the application to save data associated with invoices received by the user.  Invoices will be entered and the application will attempt to match the invoices to the Cf0925 records.  Any invoice may match 0, 1 or more Cf095 records.
##Complete
An invoice is only included in any user reports/summaries, and, it is only matched to invoices when it is considered 'complete'.  An invoice is considered complete when the following is true:
- the invoice_from field is not blank (note: in the present implementation this is the service_provider_name).  This field is considered blank if it is nil, a zero length string or consists only of spaces.
- the invoice_amount field is not nil and contains a number greater than 0
- all dates (invoice_date, service_end, service_start) that are not nil must be considered valid (see below)
- at least one date must be specified

##Valid Dates
There are 3 date fields in the Invoice model.  The Rails environment will ensure data entered for these fields must correspond to a valid date and these will be saved in the underlying database upon entry.  The application will impose further checks on the date fields to ensure that they are valid from the perspective of considering the invoice complete.
- all dates must not be in the future (date of check) and my not be older than 1 Jan 2000.
- if present, the **invoice date** must be newer or as new as any other date provided
- if present, the **service_start** must be older or as old as any other date
- if present, the **service_end** must be the same, or newer as the service_start - if service_start is provided.  It must also be the same or older as the invoice_date, if the invoice date is provided.

##service_range 
Once complete, an invoice may be matched against Cf0925 records.  The Range service_range will be used in this matching.  Since there may be 1, 2 or 3 dates specified in a completed invoice - the following table shows how the service_range will be defined, depending on which dates have been supplied (note this table assumes all dates are valid and invoice is complete)

|**invoice_date**|**service_start**|**service_end**|**service_range**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|don't care|nil|date3|date3 to date3|
|don't care|date2|nil|date2 to date2|
|don't care|date2|date3|date2 to date3|
|date1|nil|nil|date1 to date1|

##date_of_invoice
Normally, this is the invoice date, but may be derived from other dates if the invoice date is missing.  (Note this table assumes all dates are valid and invoice is complete)

|**invoice_date**|**service_start**|**service_end**|**date_of_invoice**|
|:--------------:|:---------------:|:-------------:|:---------------:|
|nil|don't care|date3|date3|
|nil|date2|nil|date2|
|date1|don't care|don't care|date1|
