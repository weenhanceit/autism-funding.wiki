The [matching process](/Matching-of-Invoice-and-Cf0925-Models) only finds `Cf0925`s that match `Invoice`s. It doesn't do more than give a collection of `Cf0925`s that match the `Invoice` based on the [criteria for matching](Matching-Invoices-and-Cf0925-Models).

Many features of the application require that `Invoice`s and `Cf0925`s be connected to each other. We call the process of connecting the two models "allocating".

The relationship between `Invoice` and `Cf0925` is many-to-many. Therefore, we need a model and table to join the two models. `InvoiceAllocation` is the model corresponding to the join table `invoice_allocations`, which joins tables `invoices` and `cf0925s`.

There are a number of different cases for allocation, which are covered below.

## New Invoice
When the invoice is new, the matched `Cf0925`s can simply be assigned to the `Invoice#invoice_allocations` association.

## Change Invoice
When there is a change to any of the data in an `Invoice` that affects the matching (`invoice_from`, 'service_start_date`, `service_end_date`, or `invoice_date`), the software has to re-match the invoice, and then [merge](#Merging-Matches-and-Allocations) the new list of matching `Cf0925`s with the existing allocations on the invoice.

## New Cf0925
When there is a new `Cf0925`, match and [merge](#Merging-Matches-and-Allocations) all the child's invoices (for the fiscal year of the `Cf0925`).

## Change Cf0925
When there is a change to the matching info of a `Cf0925` (`service_provider_name`, `agency_name`, `supplier_name`, `service_provider_service_start`, `service_provider_service_end`, `fiscal_year`), match and [merge](#Merging-Matches-and-Allocations) all the child's invoices (for the fiscal year of the `Cf0925`).

## Delete Invoice
Ensure that the delete cascades to `InvoiceAllocation`.

## Delete Cf0925
Ensure that the delete cascades to `InvoiceAllocation`. (If we were to store the calculated out-of-pocket amount for the invoice, we would have to recalculate the amount for that had  been allocated to the deleted `Cf0925`.)

## Merging Matches and Allocations
New matches are considered equal to an existing allocation when the match and the `InvoiceAllocation` are for the same `Cf0925` and `Invoice`, and the `cf0925_type` of the matched `Cf0925` is the same as the `InvoiceAllocation#cf0925_type`.

* If the matched `Cf0925` doesn't equal an existing allocation, add an `InvoiceAllocation` for it
* If an existing `InvoiceAllocation` doesn't equal any matched `Cf0925`, delete the `InvoiceAllocation`
* Otherwise, leave the `InvoiceAllocation` untouched (thus preserving any `amount` that the user might have assigned)

## Default Amount Allocations
It can be argued that in the case where an `Invoice` matches exactly one `Cf0925`, and that `Cf0925` has not been completely used up, then the allocation process could also assign `InvoiceAllocation#amount` to the maximum of the `Invoice#invoice_amount`, or the remaining available funds of the `Cf0925`.

The default amount allocation has not been implemented yet.
