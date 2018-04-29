## You can find the script for the database on this gitHub : "_fridgee_database_script.sql_"
_(https://github.com/evandadure/fridgeapp/blob/master/fridgee_database_script.sql)_

Here is a Conceptual Data Model of our database : 

![CDM_database](https://image.noelshack.com/fichiers/2018/17/7/1525032537-capture-1.png)

And a Physical Data Model :

![PDM_database](https://image.noelshack.com/fichiers/2018/17/7/1525032537-capture-2.png)

The database itself is really easy to understand : a User(ID, Username, Name and Password) possesses ingredients, called Food(ID, Name of ingredient, Type of ingredient). These ingredients are used in Recipes(ID, Recipe name, Recipe description, Recipe type, Recipe preparation time and Recipe cooking time).