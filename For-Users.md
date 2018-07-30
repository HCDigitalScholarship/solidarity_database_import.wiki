This is a documentation for users who use this app to edit the project's database.

### Get started
Go to localhost/admin, and you will need username and password to log in. Ask us to create an account for you if you do not have one.
[[ images/login.png ]]

After login, you will see the homepage of our admin interface similar to this:
[[ images/homepage.png ]]

Now you are good to go!

### Import CSV files
You are allowed to import CSV files to the following models so far:
* Contacts
* Locations
* Locations(NCUA)
* NCUA 
* NCUA (edit)
* Organizations

After you click each model, you will see a page similar to this, and clicking the import button on the upper-right corner takes you to the import interface:
[[ images/interface.png ]]

The importer has a strict requirement for the formatting of the importing file's **headers**; usually, they should be named exactly as the fields indicate:
[[ images/import_interface.png ]]

Here are the sample formats for some models (all saved as CSV):
#### Locations & Locations(NCUA)
[[ images/location_sample.png ]]

#### NCUA
[[ images/ncua_sample.png ]]

#### NCUA(edit)
[[ images/ncua_edit_sample.png ]]




