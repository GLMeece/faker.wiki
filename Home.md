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