### Common Core Metadata

#### Data Catalog

All DKAN sites provide a data catalog at /data.json, as per Project Open Data's [Slash Data Catalog Requirements](http://project-open-data.github.io/catalog/). The catalog is fully compliant with the [Common Core Metadata Schema](http://project-open-data.github.io/schema/), and will pass the [Project Open Data Validator](http://data.civicagency.org/validate?schema=&output=browser&datajson_url=http%3A%2F%2Fdemo.getdkan.com%2Fdata.json) given that all necesary data has been provided when creating datasets (for instance, "cotnact email" is not a required field, but will cause your catalog to fail validation if it is empty for any datasets).

As of 11/23/2013, Project Open Data also <a href="http://project-open-data.github.io/catalog/#inclusion-of-the-public-data-listing-as-a-record">specifies</a> that

> Each ‘data.json’ catalog file should include a record for the data asset that is the data catalog itself.

DKAN provides a record in data.json for itself, as the first record with an identifier of "1". Settings for catalog-specific fields can be edited at the API settings page at  yourdomain.com/admin/dkan/dataset_api.

#### Catalog field equivilants

Data catalog field specifications are listed in the Project Open Data [Common Core Metadata Schema](http://project-open-data.github.io/schema/), based on the [DCAT vocabulary](http://www.w3.org/TR/vocab-dcat/). Drupal fields are used to pull data for the standardized catalog. The following are required fields for all records:

data.json field | DKAN Field                | Field Label         | Content Type
--------------- | ------------------------- | ------------------- | ------------
title           | title                     | Title               | Dataset
description     | body                      | Description         | Dataset
keyword         | field_tags                | Tags                | Dataset
modified        | modified_date             | Modified Date       | Dataset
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


### RDF Markup

There is no requirement to provide syntactic markup within the HTML of an open data website. However, doing so is recomended and the [standard defined in in the catalog guidelines](http://project-open-data.github.io/catalog/#rdfa-lite) is RDFa Lite using the same DCAT vocabulary as the [JSON schema](http://project-open-data.github.io/schema/).

The listings below reflect the current state of DKAN; see [this ticket](https://github.com/nuams/dkan/issues/130) for current work being done to correct and augment these.

On dataset listing pages, the following fields are marked up with DCAT/RDFa Lite:

DKAN dataset field | DCAT RDFa Lite Property
------------------ | -----------------------
title              | dc:title

On individual dataset pages, the following fields are marked up with DCAT/RDFa Lite:

DKAN dataset field | DCAT RDFa Lite Property
------------------ | -----------------------
title              | dc:title
uuid (identifier)  | dcterms:identifier
modified_date      | dcterms:modified
release_date       | dcterms:issued

For instance, the identifier might be marked up as:

    <div property="dcterms:identifier" class="field-name-field-identifier">ae279f99-a417-4060-97fc-1de1c5a88a21</div>

On these same pages, individual DKAN resources are marked up as DCAT distributions. The entire resource listing is wrapped in a div with property *dcat:Distribution*. 

DKAN resource field | DCAT RDFa Lite Property
------------------- | -----------------------
(node URL)          | dcat:accessURL

See [Slash Data Catalog Requirements](http://project-open-data.github.io/catalog/) for more information.

