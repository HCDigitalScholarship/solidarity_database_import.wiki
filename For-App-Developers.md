This page is for app developers who want to learn the codes of this application or continue to work on it. Great work and good luck :D

#### Keywords (Control/Command + F):
* models.py
  * proxy model
  * NUCA models
* admin.py
  * django-import-export
  * geodjango and geocoding
  * auto-delete of NUCA locations
  * override admin templates

***

## models.py
Because this application is connecting to an existing **PostGIS** database, we can not change the structures of the tables easily. To avoid changing the tables when building models and migrating, we asked Django to auto-generate **all** except two of the models in this application through this command:
```
python manage.py inspectdb > models.py
```
For the same reason, [managed = False](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L88) in the internal class Meta of each model is to restrict Django to create any new table.

As you might notice, not all the models are registered on the admin page. It is because some models are the adaptation of Django, others models (or say, their corresponding tables in the database) were used for sampling or testing, and probably are no longer needed in the real production. We kept them so far, just in case you need them in the future.

### Proxy model
The model [CreditUnions](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L317) structures differently than other models. It is a [proxy model](https://wellfire.co/learn/using-django-proxy-models/) of Locations, which has its own admin interface but operating on the Locations table. That is to say, the model CreditUnions does not have its own table, and all the changes made on its data will alter the database of Locations. 

If you read the codes carefully, you might notice that the model CreditUnions does not actually include all the credit unions (which has tid == 15). In fact, it only has the ones from NCUA (National Credit Union Administration), and not all credit unions are in this agency. The reasons for us to separate CreditUnions-NCUA from Locations are: (1) the data from NCUA usually come alone, and more often than other Locations data; (2) any data existing in the database but not in the new spreadsheet indicates they are outdated and need to delete. Therefore, having a separate admin interface, and more importantly, a separate import data workflow is necessary for this project. 

The key to building a proxy model is to create a **Manager**. Here are the codes:
```
class CreditUnionsManager(models.Manager):
    def get_queryset(self):
        ncua_oid_list = list(NCUA.objects.all().values_list('oid', flat = True))
        return Locations.objects.filter(oid__oid__in = ncua_oid_list)
```
Since we did not have any field in the original table to mark which credit union belongs to NCUA, we created a new model called [NCUA](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L326) and it requires users to import the most recently imported NCUA spreadsheet which should tell us all NCUA data in the database (since any old data not in this spreadsheet have already been deleted when users import this file). And the NCUA model only has a field of oid, because having oid is adequate for us to build the proxy model. 

The idea of **get_queryset** is simple: first, we get a list of oid of NCUA; then we return the objects of which the oids are on the list.  

As for why the admin page for NCUA includes tids, it is because some data of NCUA have a wrong organization type (tid != 15). In order to let users check and update the database, we thought it would be a good idea to have the tid of each location on the table as well. And since not all organizations have a matching tid, when there is no tid for that location, we will return a string "No tid" to the table to remind users to update the database.

### Two newly added models
One, as we have already introduced above, is NCUA. There are two main functions of this model. One is to help create the **proxy model** of Locations, which we call CreditUnions (or Locations(NCUA) as shown on the admin). The other is to provide a list to **Django-import-export** so that it can use the list to check with the importing data and delete the old data which are not in the new spreadsheet. Because we need to update the database of Locations and its proxy model at first (that is we need to have the old NCUA data delete first), and then generate a new proxy model for the admin interface, users should update the data in NCUA **after** they import new spreadsheet to CreditUnions (Locations(NCUA)). 

An easy way for users to update the data in NCUA is to first delete all data, then import the new spreadsheet of NCUA's oids. So, we added an action `Delete all NCUA `to the admin so that users can delete all the data by clicking any one of the checkboxes and selecting this action. (**TODO**: *We tried to add an intermediate page which asks users to confirm their action before data are deleted. However, the admin can not get POST data from the intermediate page so it never reaches the delete command.*)

The other is [NCUA_edit](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L333). This model is to help users edit the raw data from NCUA. There are more than 20,000 locations in NCUA spreadsheet, but each location does not have the oid, which is the key to import Locations data and build relationships with other tables. Usually looking up the oid for each location is done manually and very inefficient. Now with this model, the oid can be auto-filled by **Django-import-export** if the location is already in the database; for the new location, the oid will be empty and left for users to create or update. This model can reduce a great amount of work for users. 
 
## admin.py
### Django-import-export
[Django-import-export](https://django-import-export.readthedocs.io/en/latest/index.html) is a big chunk of this application. Because users need to import a large number of data in CSV format periodically, Django-import-export plays a very important role to let users conveniently import and edit the data of a large number.  Also, there are a few special situations which require somewhat complicated importing process (ex. some values should be auto-generated, or some old entries should be auto-deleted), so studying the [import data workflow](https://django-import-export.readthedocs.io/en/latest/import_workflow.html) of Django-import-export is very helpful for customizing this widget and realizing the goals.

#### To work with Foreignkey relationship
Things will be a little bit complicated with foreignkey or manytomany relationship when users try to import new data, because when we import new values, we want to simultaneously create these values in the other tables that have the relationship. In this application, we customized a foreignkey widget, [OidWidget](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L30), and [here](https://github.com/django-import-export/django-import-export/issues/318) is the reference of how to use this widget.  

### GeoDjango and Geocoding
If you want to know more details about how to start a GeoDjango project and how Geocoding works, please refer to the [ds-cookbook](https://github.com/HCDigitalScholarship/ds-cookbook).

This project uses **GeoDjango** to display its location data as points on the map. In the model Locations, [geographic_location](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L304) is a Pointfield, which is one of the spatial fields of GeoDjango and only needs longitude and latitude to generate a point. 

In this project, Locations data is usually created or updated through the import of CSV files; the files only provide address information without any point-field value in geographic_location. So we use **Geocoding** to convert the addresses into geographic coordinates for our Pointfield. 

We customized the workflow of **Django-import-export** to do the geocoding row by row so that the database automatically gets the point-field data when users import the spreadsheets of Locations data. However, Geocoding charges us some money every time when we use it. To reduce the cost, we want to make sure we do not do duplicate work; that is, we want to skip the current row if the address is already in the database and has a point-field value in the geographic_location field. That is why we overrode the [skip-row()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L85) method, (and make sure you switch the default value of [skip_unchanged](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L83) to True under the class Meta).

After skip-row() filters our importing data, the rest is passed to [before_save_instance()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L85). Firstly, we extract address information from each importing row in form of string; secondly, we do the geocoding by calling [google()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/geocode.py#L5) in `geocode.py`, which returns a bunch of geographic information in JSON (for more details, please go to the Cookbook); later, we use if statement to filter the geocoding result, in case the result is not valid (empty), and then get the longitude and latitude from the returning JSON; finally, we turn the coordinate into a point-field value by using [Point()](https://stackoverflow.com/questions/48293366/migrate-to-geodjango-points-from-longitude-latitude) and store it in the field of geographic_location.

So now, when we open each Locations object on the admin page, we can see the address shown as a point on the map widget.

### Auto-delete
As we have talked in **Proxy model**, the proxy model CreditUnions requires auto-delete the old data, that does not appear in the new importing spreadsheet, from the database, while keeping other functions (ex. geocoding) same as Locations. So we extended the workflow of **Django-import-export** again to achieve auto-delete.

At first, under the class CreditUnionResource we add a variable [imported_row_pks](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L134) to collect the ids of all imported rows, and at the method [before_import()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L146) we reassign this variable as an empty list to clean up the leftover values from the last import.

Then, we need to collect the ids of imported rows. There are two types of imported rows: one is skipped row and the other is un-skipped row. As we have introduced in **GeoDjango and Geocoding**, we skip the row which has the address already in the database, so these rows will not get into the rest importing process and therefore will not append to the Result. Thus, we need to [collect their ids](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L164) before they are skipped. But you might ask, why not now collect the ids of other un-skipped rows as well? This is because so far the un-skipped rows (that they are new to the database) do not have an id yet, so if you collect their ids here, you will get None type value in your list. 

So when do we collect the ids of un-skipped rows? We do this after they are saved and get the ids([after_save_instance()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L175)).

Finally, in the method [after_import()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L178), which is almost a final step of the import workflow, we get a queryset of NCUA locations we had before, based on their oids recorded by the model NCUA (notice that users have not updated the data in this model yet, so **ncua_oid_list** represents "what NCUA we had"). Then we use **imported_rows_pks** to exclude the locations whose oids appear in the list of the imported rows, and delete the rest that is not in the spreadsheet. [Here](https://stackoverflow.com/questions/40743110/django-import-export-change-remove-records-absent-in-uploaded-file-against-db) is the reference of this method. 

### Override Django-import-export admin template
To override the admin template of another app is somewhat complicated. Studying this [documentation](https://docs.djangoproject.com/en/2.0/howto/overriding-templates/) is very helpful to understand how this works. (In this application, we used the first method.)

The reason for overriding the admin template of Django-import-export is that we want to tell users how many locations will be deleted when they import NCUA spreadsheet, and it is a good idea to have a preview of these locations for users to check. 

But for Django-import-export, only the variable **result** is passed to the template, and this variable is firstly constructed by the class [Result](https://github.com/django-import-export/django-import-export/blob/master/import_export/results.py#L28) in `results.py`. We need to customize Result and add one property to record which ones are the deleted rows. So we created [myResult](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/myresults.py#L11) in `myresults.py` and overrode the classmethod [get_result_class()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L144) to return myResult. And in [after_import()](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L178), we use a for loop to collect the rows right before they are deleted so that we can use this variable in the template. And we only overrode the methods in CreditUnionsResource, because only CreditUnions(NCUA) needs a different template. (notice that we also wrote a property for counting the number of deleted rows, but we replaced it with {{ variable | length }} in the template, so this property now is useless.)

In `templates/admin/import_export/import.html`, we copied the whole template from the original HTML, and overrode it by adding an [if statement](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/templates/admin/import_export/import.html#L79) to specify the situation when we need to use our customized template. We have two buttons to show two tables individually, one of which is the preview table and the other is our table for deleted locations. At the same time, we added the total numbers of imported rows or deleted rows to the tables (even for the default table) by using {{ variable | length }}.




