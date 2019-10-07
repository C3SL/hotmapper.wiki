# Known Bugs in v1.0

* Insertion fails when header column of data csv has quotes as string delimiters
    * Fixed in dev (28/09/19)
<br/><br/>
    
* Mapping fails when two database columns have a direct map to a header of data csv
    * Fixed in dev (18/09/19)
<br/><br/>
    
* Aggregations/denormalizations doesn't work withouat the column "ano_censo"
    * Fixed in dev (26/08/19)
<br/><br/>
    
* Remap fails with you modified a column type

* Insertion fails when the header of the data csv contains '.'

* Insertion fails if a primary columns is an aggregation/denormalization (contains a ~CASE)