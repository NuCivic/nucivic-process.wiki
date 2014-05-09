### Common Core Metadata

#### Data Catalog

All DKAN sites provide a data catalog at /data.json, as per Project Open Data's [Slash Data Catalog Requirements](http://project-open-data.github.io/catalog/). The catalog is fully compliant with the [Common Core Metadata Schema](http://project-open-data.github.io/schema/), and will pass the [Project Open Data Validator](http://data.civicagency.org/validate?schema=&output=browser&datajson_url=http%3A%2F%2Fdemo.getdkan.com%2Fdata.json) given that all necesary data has been provided when creating datasets (for instance, "cotnact email" is not a required field, but will cause your catalog to fail validation if it is empty for any datasets).

As of 11/23/2013, data catalogs should list themselves as records. The catalog JSON will validate without this, but we are currently seeking clarity on the requirements and will add this when we have it. See: nuams/dkan/issues#129

#### Catalog field equivilants

Data catalog field specifications are listed in the Project Open Data [Common Core Metadata Schema](http://project-open-data.github.io/schema/). Drupal fields are used to pull data for the standardized catalog. The following are required fields for all records:

data.json field | DKAN Field                | Field Label         | Content Type
--------------- | ------------------------- | ------------------- | ------------
title           | title                     | Title               | Dataset
description     | body                      | Description         | Dataset
keyword         | field_tags                | Tags                | Dataset
modified        | changed                   | n/a                 | Dataset
publisher       | og_group_ref              | Publisher           | Dataset
contactPoint    | field_contact_name        | Contact Name        | Dataset
mbox            | field_contact_email       | Contact Email       | Dataset
identifier      | uuid                      | n/a                 | Dataset
accessLevel     | field_public_access_level | Public Access Level | Dataset

The following fields are considered "required if applicable" in the [schema specification](http://project-open-data.github.io/schema/#common-core-required-if-applicable-fields). In practice this means that if the field contains a value in DKAN, the field will be included in the data.json catalog (with the above required fields, the field will be included whether or not it contains a value).

data.json field | DKAN Field                | Field Label         | Content Type
--------------- | ------------------------- | ------------------- | ------------
accessURL       | (node path)               | n/a                 | Dataset
webService      | api/3/action/package_show?id=[uuid] | n/a       | Dataset
format          | none (see distribution)   | n/a                 | Resource
license         | field_license             | License             | Dataset
spatial         | field_spatial_geographical_cover | Spatial / Geographical Coverage Location | Dataset
temporal        | field_temporal_coverage   | Temporal Coverage   | Dataset

The following fields are "required if applicable" but not yet provided by DKAN:

| data.json field    |
| ------------------ |
| bureauCode         |
| programCode        |
| accessLevelComment |

The following fields from the ["expanded fields" section of the schema specification](http://project-open-data.github.io/schema/#expanded-fields) are currently implemented in DKAN:

data.json field | DKAN Field                | Field Label         | Content Type
--------------- | ------------------------- | ------------------- | ------------
distribution    | (see table below)         | n/a                 | Resource
references      | field_related_content     | Related Content     | Dataset
language        | language                  | Language            | Dataset
granularity     | field_granularity         | Granularity         | Dataset

[Distributions in the Project Open Data schema](http://project-open-data.github.io/schema/#distribution) are concatenations of other fields (accessURL and format). They are roughly analogous to resources in DKAN:

distribution field | DKAN Field                | Field Label         | Content Type
------------------ | ------------------------- | ------------------- | ------------
accessURL          | field_upload (uri)        | Upload              | Resource
format             | field_upload (filemime)   | Upload              | Resource


#### RDFa Markup

Dataset markup throughout a site also provides [RDFa Lite](http://www.w3.org/TR/rdfa-lite/) metadata within HTML tags. For instance, the sample "Gold Prices in London" dataset will be rendered on a listing page as:

    <h2 property="dc:title" datatype=""><a href="/dataset/gold-prices-london-1950-2008-monthly">Gold Prices in London 1950-2008 (Monthly)</a></h2>

See [Slash Data Catalog Requirements](http://project-open-data.github.io/catalog/) for more information.

