This page is for web developers who want to learn the codes of this application or continue to work on it. Great work and good luck :D

#### Keywords (Control/Command + F):
* models.py
  * proxy model
  * NUCA models
* admin.py
  * django-import-export
  * geodjango and geocoding
  * auto-deletion of NUCA locations
  * override admin templates

***

## models.py
Because this application is connecting to an existing **PostGIS** database, we can not change the structures of the tables easily. To avoid changing the tables when building models and migrating, we asked Django to auto-generate **all** except two of the models in this application through this command:
```
python manage.py inspectdb > models.py
```
For the same reason, [managed = False](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L88) in the internal class Meta of each model is to restrict Django to create any new table.

As you might notice, not all the models are registered on the admin page. It is because some models are the adaptation of Django, others models (or say, their corresponding tables in the database) were used for sampling or testing, and probably are no longer needed in the real production. We keep them so far, just in case you need them in the future.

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
Since we did not have any field in the original table to mark which credit union belongs to NCUA, we created a new model called [NCUA](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L326) and it requires users to import the most recent imported NCUA spreadsheet which should tell us all NCUA data in the database (since any old data not in this spreadsheet have already been deleted when users import this file). And the NCUA model only has a field of oid, because having oid is adequate for us to build the proxy model. 

The idea of **get_queryset** is simple: first, we get a list of oid of ncua; then we return the objects of which the oids are on the list.  

As for why the field of oid is a foreign key to Organizations, it is because some data of NCUA have a wrong organization type (tid != 15). In order to let users easily check and update the data by displaying tid as well on the admin page of NCUA, we thought it could be easier to have a foreign key relationship with Organizations since oid and tid are paired in the model [OrgAndTypeAssoc](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L386). But using CharField probably does not make any big difference.

### Two newly added models
One, as we have already introduced above, is NCUA. 

The other is [NCUA_edit](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L333). This model is to help users clean up the raw data from NCUA. There are more than 20,000 locations in NCUA spreadsheet, but each location does not have oid, which is the key to import Locations data and build relationships with other tables. Usually looking up the oid for each location is done manually and very inefficient. Now with this model, the oid can be auto-filled by **Django-import-export** if the location is already in the database; for the new location, the oid will be empty and left for users to create or update. This model will reduce a great amount of work of users. 
 
## admin.py
### Django-import-export
[Django-import-export](https://django-import-export.readthedocs.io/en/latest/index.html) is a big chunk of this application. Because users need to import a large number of data in CSV format periodically, Django-import-export plays a very import role to let users conveniently import and edit the data of a large number.  Also, there are a few special cases which require somewhat complicated importing process (ex. some values should be auto-generated, or some old entries should be auto-deleted), so studying the [import data workflow](https://django-import-export.readthedocs.io/en/latest/import_workflow.html) of Django-import-export is very helpful for customizing this widget and realizing the goals.

#### How to work with Foreign key relationship

### GeoDjango and Geocoding
For how to start a GeoDjango project and how Geocoding works, please refer to Cookbook.

This project needs GeoDjango and Geocoding for its Locations data, so that the map widget can automatically show these locations in form of points. In the Locations model, [geographic_location](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/models.py#L304) is a Pointfield, which is one of the spatial fields of **GeoDjango** model and only needs longitude and latitude to generate a point on the map. 

Locations data is usually created or updated through a CSV file; this file only provides address information without any point-field value in geographic_location. So we need **Geocoding** to transform an address to a pair of longitude and latitude to make GeoDjango work. 

We customized the workflow of **Django-import-export** to do the geocoding and generate the point-field values for geographic_location row by row when users import data. However, Geocoding charges us some money every time when we use it. To reduce the cost, we need to make sure we do not do duplicate work; that is, we want to skip the current row if the address is already in the database and has a point-field value in the geographic_location field. That is why we overrode the [skip-row](https://github.com/HCDigitalScholarship/solidarity_database_import/blob/master/data/admin.py#L85) method. 

### Auto-deletion Credit Unions
### Override Django-import-export admin template