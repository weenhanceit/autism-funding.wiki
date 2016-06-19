Should Address and PhoneNumber be normalized into separate tables? It's easier to answer if we can identify some of the key criteria we would use to make the decision: [Phil, please add your criteria.]

* Must allow us to print the forms

If we put PhoneNumber in a separate table, then the question arises as to how to relate PhoneNumber to other tables. In the case where a Parent may have multiple phone numbers, the PhoneNumber table would contain a parent_id, which would be a foreign key back to the Parent table. There would be 0, 1 or many phone numbers for each Parent. 

The only phone number I could see requested on the forms from parents is the "daytime phone number." On a quick scan I could only see one address. The service provider invoice might have a different payee than the actual provider -- something to consider when we get to service providers.

Where the phone numbers are attributes of another table (like Person), we're limited to types of phone number by the database design, but storing and retrieving phone numbers is easy (although if your application requires search by phone number, you have to code the search on multiple attributes in one table, which isn't as simple as searching a single attribute). A table of phone numbers and a type field, where type is commonly one of: "home", "work", or "cell" is easy to search on, and allows a variable number and types of phone number per person. Depending on the application, there may be some decisions to be made around which number in our database maps to fields on printed forms, or to send to other systems in messages.

This works unless the FundedPerson can also have one or more phone numbers. If this is the case (and perhaps it should be so anyway) then we should not have separate Parent and FundedPerson tables - but a single Entity table, each entity having a entity_type of 'parent', 'guardian', 'funded person', etc.

What is the proper way to store phone numbers? This is in terms of data model, not the user interface. Storing as a single character string allows for very flexible international phone numbers. Since the child has to be resident in BC, we really should only concern ourselves with North American numbers. This means that we should have an area code (CHAR(3)), exchange (CHAR(3)), number (CHAR(4)) and extension (CHAR(5) [although it's not clear what benefit is obtained from breaking down the phone number). This would be easier to check for completeness on entry.

Of course, we want to allow other provinces when we support forms for them. That's a point of validation at the level of application, not data model.

Or we can use https://github.com/daddyz/phonelib, to validate phone numbers from anywhere in the world. 

It's not as clear cut on the addresses, but check out the three options on this page: https://www.quora.com/What-is-the-best-street-address-gem-for-Ruby-on-Rails. 