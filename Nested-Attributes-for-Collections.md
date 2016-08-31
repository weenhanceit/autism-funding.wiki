When Rails generates some `fields_for` for a collection within a form, the input elements look like this (this is actually from the Relationship project, not Autism Funding):
```
<input type="hidden" value="168032384" name="person[phones_attributes][0][id]" id="person_phones_attributes_0_id" />
<p>
  <label for="person_phones_attributes_0_phone_type">Phone type</label>
  <input type="text" value="Mobile" name="person[phones_attributes][0][phone_type]" id="person_phones_attributes_0_phone_type" />
  <label for="person_phones_attributes_0_number">Number</label>
  <input type="text" value="2222222222" name="person[phones_attributes][0][number]" id="person_phones_attributes_0_number" />
</p>
```
The name of the HTML element pretty much looks like the Ruby syntax for accessing the hash, except that the keys would by symbols or strings. The ID strips out all the brackets and replaces them with underscore (except at the beginning and end of the string, of course).