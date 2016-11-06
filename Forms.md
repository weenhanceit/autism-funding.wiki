## Form Builder
As of this writing, we're using the `rails_bootstrap_form` gem, and augmenting it with our own form builder. The form builder specific to this app is in `app/helpers/autism_funding_form_builder.rb`, and the generic We Enhance IT form builder is in `app/helpers/weit_form_builder.rb`. 

To use this setup, the `Gemfile` has to have
```
gem rails_bootstrap_form
```
and then when you build a form, call it like this:
```
bootstrap_form_for(object, builder: AutismFundingFormBuilder) do |f|
...
```
## Style
We're just learning this, so a lot of the code at the time of this writing is a mishmash of styles and approaches. Some thoughts:

* Try to achieve what you need by overriding the standard rails helpers, or following that approach, in the `AutismFundingFormBuiler` class. For example, we've created a `postal_code_field` helper that formats Canadian postal codes. We've also overridden the `phone_field` helper to give defaults that we want. (These will likely migrate to the `WeitFormBuilder` class)
* The above is a bit tedious to debug, however, since you have to manually restart the server each time you change the form builder files
* Putting more of the form layout into a helper, rather than a view, seems to make it more obvious how to share code, but also makes some things harder (you have to be more conscious about concatenating strings, and making sure they're HTML safe). Changes to code in regular helpers is recognized by Puma or Spring so you don't have to manually restart the server every time you change the helper