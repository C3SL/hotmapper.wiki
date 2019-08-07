# Welcome to the HOTMapper Tutorial #WIP
Here you'll learn how to set your environment, create your table, and insert data into it.

## Summary
* [Setting your environment](#setting-your-environment)
* [Adjusting your HOTMapper Settings](#adjusting-your-hotmapper-settings)

## Setting your environment
In this section we'll look at how to get MonetDB working with hotmapper.
#### Important: 
    The MonetDB Apr2019 (11.33.3) version should be avoided, because it has a bug when inserting into a table with multiple constraints. It's already fixed in their nightly build so you should be fine using any superior version or the August2018 one.

#### Getting MonetDB
You can get your MonetDB installation following [their instructions](https://www.monetdb.org/Downloads).

Be sure to create and start your farm, if you didn't already, using:
~~~Bash
$ monetdbd create my-dbfarm
$ monetdbd start my-dbfarm
~~~
If you didn't set a systemctl command for your farm remember to start it every time you reboot your OS.

To create a new bank, and remove it from maintenance mode(to avoid a very high memory usage):
~~~Bash
$ monetdb create hotmapper-demo
$ monetdb release hotmapper-demo
~~~

#### Getting HOTMapper dependencies
Let's create a new virtual environment and install the requirements.

Be sure that you have installed pip3, virtualenv and python 3.5+.

Inside the hotmapper folder execute the following commands:
~~~Bash
$ python3 -m venv env
$ source env/bin/activate
$ pip -r requirements.txt
~~~

## Adjusting your HOTMapper Settings
Now that you have a working monetdb database it's needed to verify the HOTMapper settings to be sure it'll work with it.

First, using your favourite editor, open the file settings.py contained inside your HOTMapper folder.

Set the DATABASE variable to yours.

    DATABASE = 'hotmapper_demo'

Verify the locations of your mapping protocols folder and table definitions. If you cloned the master repository it should already be correct and the folders already exist.

    MAPPING_PROTOCOLS_FOLDER = 'mapping_protocols'
    TABLE_DEFINITIONS_FOLDER = 'table_definitions'

