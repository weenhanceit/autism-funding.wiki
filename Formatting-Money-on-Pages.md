We would like a consistent user experience for the format of money (or other numeric values), and one that is also easy to implement and test. The experience should be forgiving in what it accepts, and consistent in what it produces. To that end, when dealing with money:

1. The back end always formats numbers with a thousands separator, a decimal separator, and two decimal places
2. The front end formats numbers the same as the back end, on every on change event
3. The front end also formats numbers the same as the back end when it sets number fields directly (as these won't get formatted by the change event)
4. Sometimes the page may show a currency indicator
5. Back end and front end should behave exactly the same in terms of accepting numbers
  1. Strip leading and trailing white space
  2. Strip currency indicator
  3. Strip thousands separator
  4. Convert the number
  5. [Bonus marks] Confirm that the entire string was consumed when converting the number

### Implementation Notes
* Rails has `number_to_currency`. With the `:unit` parameter, we can produce 1) easily

        number_to_currency('123456', unit: '')

* Javascript has `toLocaleString()` (https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Number/toLocaleString) with options to format numbers (but see below)

        Number(123456.123).toLocaleString('en-CA',{minimumFractionDigits: 2, maximumFractionDigits: 2});
        "123,456.12"

* The example above has to be generalized to the default locale of the browser
* Rails delimiter (thousands) and separator (decimals) are:

        I18n.t('number.format.separator') # <= '.' on a US English system
        I18n.t('number.format.delimiter') # <= ',' on a US English system

* Does being permissive on input mean we strip non-digit characters from the input as well? Do we allow multiple thousands delimiters, or thousands delimiter out of place?

### Browser Compatibility
It looks like `toLocaleString()` isn't supported in Safari, and may not be supported in Webkit (or at least, all the options aren't supported). I wouldn't mind not properly supporting Safari, since it really only affects what the user sees, but if the problem is in Webkit, that's not good. The reason it's not good is that Capybara uses Webkit, and so does Poltergeist (TBC). So our tests wouldn't really be reflecting what we see in the browser.

MDN says that Safari 10 and Webkit supports `toLocaleString()`. It also suggest using the `Number.format` property.

### Comments

1.) Although this comment will likely be deemed as "out of order", most of thinking in this wiki could be generalized so that we have a consistent user experience for all text box input, including text, integers and fixed numbers.  Although we will likely not address this at this time, the ramification of a general approach is that all text boxes are initialized consistently, and all text boxes have a change event javascript handler that will ensure that they are formatted consistently.

2.) When formatting numbers for currency and fixed numbers - do we round extra decimal places or do we truncate extra decimal places?

3.) I suggest that on numbers input that we begin by stripping off all non-numeric and non period characters.  Thus a user entering ' 5x7 8h$4.0923 ' would see his/her input formatted as '5,784.92'.  I further suggest that, in the case of multiple decimal points entered, only the first period be considered.  ('$5 5.561.90' would result in '55.56').  Adopting this approach makes it simpler to interpret input and they will be less requirement to ask questions of the user.

