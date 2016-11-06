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

## Partials
Some random thoughts/learnings about partials:

* Rails goes up the folder hierarchy to find the partial when you don't specify which directory it's in, so shared partials should really go somewhere like `app/views`. That might clutter that level of the tree, but it makes it easier to use a partial
* The default object in the partial comes from the name of the partial, not from the type of the object passed in
* The render call uses the type of the object to find the partial, if you don't explicitly give a partial file name
* Partials are way more useful if you _don't_ write them using instance variables. (Many simple Rails examples show the partial with instance variables.) Name the partial after the object, if at all possible, so that you have a local variable with an appropriate name available, or pass in the object via the `locals:` option
