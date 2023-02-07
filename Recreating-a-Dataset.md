Synthea allows users to exactly recreate a dataset when the same input parameters are provided. 

## Requirements


## Expectations

## Limitations

Certain export formats have known limitations, and results across runs may not be exactly identical unless additional criteria are met. 


 - CSV Exporter, claim_transactions.csv
   - The CSV exporter uses a monotonically increasing value for "ChargeID" which is shared across all patients. If Synthea is run with only a single thread and all the same settings, 2 runs will be exactly identical. If the run uses multithreading, then the order of exports will be different, and different entries in this file will receive different IDs and ChargeIDs
 - CCDA Exporter
   - Any instance where a Synthea HealthRecord.Entry maps cleanly to a single CCDA template will be fine, but instances where one Entry maps to multiple templates still use the randUUID() method. For example see conditions.ftl - the Entry UUID is assigned to the "problem act template" (line 17) but there is another UUID down in the nested "Problem observation template" below (line 33) which is left as randUUID(). (The randUUID will still evaluate to the same thing given the exact exact same settings, but is not guaranteed in all cases)

#### Risk of UUID collision
The risk of UUID collision within a single run of synthea of arbitrary size is designed to be acceptably low. However if the same seed is used across multiple populations intended to be unique (for example, running different US states with the same seed) then the risk of UUID collision increases significantly. For this reason it is recommended to use different seeds when combining multiple runs of synthea into a single population.

## Technical Details
There are two general principles involved in ensuring consistency:
1. Use the Person object as the sole source of randomness, do not add other sources of randomness (eg, do not create a new instance of java.util.Random)

2. Do not use randomness in the exporters unless there is no clean alternative.


Other things to avoid:

 - Iterating over or selecting from non-sorted collections, for example HashMaps. HashMaps with the same contents may appear to have consistent order across runs, but this is not guaranteed (in particular across different operating systems).

### Relevant Historical PRs
https://github.com/synthetichealth/synthea/pull/756  
https://github.com/synthetichealth/synthea/pull/760  
https://github.com/synthetichealth/synthea/pull/1237  
https://github.com/synthetichealth/synthea/pull/1249

