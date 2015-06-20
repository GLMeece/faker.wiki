# Welcome to Greg's Faker Fork wiki!

I intend to address a few minor short-comings of the current Faker data set. This wiki is a place to put my notes.

## U.S. English Person Provider

### File Location

* `faker\providers\person\en_US\__init__.py`

### Contents
```python
from ..en import Provider as PersonProvider

class Provider(PersonProvider):
    pass
```

### Issue

What this means is the U.S. English person name provider derives entirely from the "generic" English (read "U.K. English") provider. That skews the name base towards a very European distribution. 
![Not That There's Anything Wrong With That](http://rotter.name/User_files/nor/53b551861168952f.jpg)

#### Distribution Breakdown of Generic English Person Provider
* Female names - 3932
* Male names - 3272
* Last Names - 474

## Proposed Update

I intend to provide an alternate data set based on the latest data provided by the [U.S. Census Bureau](http://www.census.gov/).  Unfortunately, the latest data for last names is provided for the 2000 census, whereas the first name data is from the 1990 (!) census. Although dated, this is the "freshest" real data sets we have from an official, canonical sources.

You will find downloadable data files at the following links:

* [2000 Census - Surnames](http://www.census.gov/topics/population/genealogy/data/2000_surnames.html)
* [1990 Census - First names and Surnames](http://www.census.gov/topics/population/genealogy/data/1990_census/1990_census_namefiles.html)

## Proposed Approach

I intend to essentially copy the existing "generic" [English Person provider Python file](https://github.com/joke2k/faker/blob/master/faker/providers/person/en/__init__.py) into the `en_US\__init.py__` file, whilst replacing the name data with what the U.S. census provides. 

### Challenges

* The data from the census bureau is in a less-than-optimal format. For example, the name data is **IN ALL CAPS** (really, U.S. government - who does that?). 
* I will need to transform the names such that first names are transformed from <u>ALL CAPITALS</u> to <u>Title Text</u>.
* I will need to create a decent RegEx so that last names are transformed with some level of intelligence so that names like O'Connor, McBride, etc. are addressed properly.
* A final run-through by hand will be needed to catch any edge cases, etc.
* Once the data is cleaned up, I will need to create a formatting function to make it align as it currently does so that the appearance is consistent with the existing Python file.
