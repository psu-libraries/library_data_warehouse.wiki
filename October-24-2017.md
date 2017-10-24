Agenda
  * Interview update

   * Tentative data template


***
## Data source template


    commercial_name: <name used by the vendor>

    common_names: <name of data source as it is used in the libraries, may be more than one. maybe historical names>

    previous_data_sources: <somehow link legacy data sources to the one that now exists i.e. ems --> ask.spaces>

    location: <where to access the data, URL or some other resource locator>

    description:  <describe the resource>

    local_contact: <who to contact locally about the resource>

    vendor_contact: <who or where to contact at the vendor>

    access:  <how to access the data, ie. API, web form, db query>

    Notes:  <any other notes>

    Data Dictionary: <inline or location to supporting file>


***

## Data Dictionary Template

file name should be source name. i.e. desktracker.txt (yml)
need to also record destination table but this happen after this committee is done.

    source_field_name:  field name as it is in the data source

    warehouse_field_name: this may need to be different for a variety of reasons

    description: describe the content of the field

    type:  integer|float|string|text|boolean|enumerated|date|time|date_time|timestamp

    size: (maybe)

TODO: review DDI and EML for potential additional information.

***

## Migrations 

Document migrations from legacy sources to the one that supplanted it. 
 

