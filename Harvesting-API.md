# Harvesting API

## Summary

This program uses the GeoNetwork 'change' API to obtain a feed records that are new, modified, deleted or had their child/parent changed.

Location of the 'change' API:
@https://maps.canada.ca/geonetwork/srv/api/0.1/records/status/change?@

## Locations

### Github repository

[HNAP_JSON_Harvest](https://github.com/Canadian-Geospatial-Platform/HNAP_JSON_Harvest)

### CloudFormation

`hnap-json-harvester-HnapJsonHarvester2-XYZ`

### Usage and test cases

*Note: runtype and fromDateTime cannot be used together*

**Default behaviour**

Default behaviour (i.e., no additional parameters): This program will look backwards 11 minutes.

<pre>
I.e., ?fromDateTime=XYZ, where XYZ is exactly 11 minutes prior and in ISO 8601 datetime format.
</pre>

**Reload all JSON records **

<pre>
?runtype=full
</pre>

**Insert a specific JSON record**

<pre>
?runtype=insert_uuid&uuid=$SOME_UUID
</pre>

**Delete a specific JSON record**

<pre>
?runtype=delete_uuid&uuid=$SOME_UUID
</pre>

**Load all records since a specific datetime**

Note: dateTime is in ISO 8601

<pre>
?fromDateTime=yyyy-MM-ddTHH:mm:ssZ
</pre>

<pre>
E.g., ?fromDateTime=2021-04-29T00:00:00Z
</pre>

**Load all records up to a specific datetime**

Note: dateTime is in ISO 8601

<pre>
?toDateTime=yyyy-MM-ddTHH:mm:ssZ
</pre>

<pre>
E.g., ?toDateTime=2021-04-29T00:00:00Z
</pre>

**Load all records between specific datetimes**

Note: dateTime is in ISO 8601

<pre>
?fromDateTime=yyyy-MM-ddTHH:mm:ssZ&toDateTime=yyyy-MM-ddTHH:mm:ssZ
</pre>

<pre>
E.g., ?fromDateTime=2021-04-29T00:00:00Z&toDateTime=2021-09-29T00:00:00Z
</pre>

### Fail-safe

If GeoNetwork (https://maps.canada.ca/geonetwork) is inaccessible then exit.

