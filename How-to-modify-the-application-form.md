# How To Modify the Application Form

## Adding a new field

* Add the new field definition to the form in formcontext/form.py
* Add the field name to the renderer in the relevant render group in formcontext/render.py
    * If this is a conditional field you also need to put it in suggestions_and_journals.js
* Add the field to the application (and journal) model object struct
* Add the field to the application (and journal) API struct
* Add getters and setters to the application/journal model object
* Add field to incoming/outgoing form crosswalks for application (and journal) in formcontext/xwalk.py
* Check the application to journal conversion in models/application.py:make_journal
* Update the test fixture for the model object, form info and API struct
* Update the tests which look at number of questions (test_formrender.py)
* Run the tests!


## Modifying the choices for a field

* Modify the Choices method to return the appropriate choices for the field
* Check the default value selection methods in Choices to ensure they return the right thing
* Check the application (and journal) model object struct for allowed_values
* Check the application (and journal) API struct for allowed_values
