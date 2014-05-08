### Common Core Metadata

#### Data Catalog

All DKAN sites provide a data catalog at /data.json, as per Project Open Data's [Slash Data Catalog Requirements](http://project-open-data.github.io/catalog/). The catalog is fully compliant with the [Common Core Metadata Schema](http://project-open-data.github.io/schema/), and will pass the [Project Open Data Validator](http://data.civicagency.org/validate?schema=&output=browser&datajson_url=http%3A%2F%2Fdemo.getdkan.com%2Fdata.json) given that all necesary data has been provided when creating datasets (for instance, "cotnact email" is not a required field, but will cause your catalog to fail validation if it is empty for any datasets).

As of 11/23/2013, data catalogs should list themselves as records. The catalog JSON will validate without this, but we are currently seeking clarity on the requirements and will add this when we have it. See: nuams/dkan/issues#129

#### Catalog field equivilants

Data catalog field specifications are listed in the Project Open Data [Common Core Metadata Schema](http://project-open-data.github.io/schema/). Drupal fields are used to pull data for the standardized catalog. The following are required fields for all records:

data.json field | Drupal Field              | Field Label         | Content Type
--------------- | ------------------------- | ------------------  | ------------
title           | title                     | Title               | Dataset
description     | body                      | Description         | Dataset
keyword         | field_tags                | Tags                | Dataset
modified        | changed                   | n/a                 | Dataset
publisher       | og_group_ref              | Publisher           | Dataset
contactPoint    | field_contact_name        | Contact Name        | Dataset
mbox            | field_contact_email       | Contact Email       | Dataset
identifier      | uuid                      | n/a                 | Dataset
accessLevel     | field_public_access_level | Public Access Level | Dataset

#### RDFa Markup

Dataset markup throughout a site also provides [RDFa Lite](http://www.w3.org/TR/rdfa-lite/) metadata within HTML tags. For instance, the sample "Gold Prices in London" dataset will be rendered on a listing page as:

    <h2 property="dc:title" datatype=""><a href="/dataset/gold-prices-london-1950-2008-monthly">Gold Prices in London 1950-2008 (Monthly)</a></h2>

See [Slash Data Catalog Requirements](http://project-open-data.github.io/catalog/) for more information.

