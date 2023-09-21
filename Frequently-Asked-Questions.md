## Table of Contents 
- [Does Synthea have data about ___ ?](#does-synthea-have-data-about-___-)
- [Does Synthea have data in format ___ ?](#does-synthea-have-data-in-format-___-)
- [Does Synthea have data for region ___ ?](#does-synthea-have-data-for-region-___-)
- [How can I generate data for the entire US?](#how-can-i-generate-data-for-the-entire-us)
- [How do I use Synthea to produce data for my FHIR Implementation Guide?](#how-do-i-use-synthea-to-produce-data-for-my-fhir-implementation-guide)
- [How do I get only data for a certain condition of interest?](#how-do-i-get-only-data-for-a-certain-condition-of-interest)

(Note to wiki editors: use https://github.com/jonschlinkert/markdown-toc for updating this ToC if you add/change several items)

## Does Synthea have data about ___ ?
Synthea includes data representing the progression and treatment of the most common diseases and conditions, but by no means does Synthea include every known disease.

Synthea currently has over 90 different modules which have expanded beyond the original "_Two Top Tens_" that the project started with (see the table below).

Top 10 Reasons Patients Visit PCP | Top 10 Years of Life Lost
----------------------------------|--------------------------
Routine infant/child health check | Ischemic Heart Disease
Essential Hypertension | Lung Cancer
Diabetes Mellitus | Alzheimer’s Disease
Normal Pregnancy | COPD
Respiratory Infections (Pharyngitis, Bronchitis, Sinusitis) | Cerebrovascular Disease
General Adult Medical Examination | Road Injuries
Disorders of Lipoid Metabolism | Self-Harm
Ear Infections (Otitis Media) | Diabetes Mellitus
Asthma | Colorectal Cancer
Urinary Tract Infections | Drug Use Disorders (limited to Opioids)

The best place to start is by reviewing the modules available in the Module Builder: https://synthetichealth.github.io/module-builder/

Alternatively, you can run the `concepts` gradle task to create a CSV file at `./src/concepts.csv` with all the concepts (codes from SNOMED, LOINC, RxNorm, etc) that Synthea can use to populate records:
```sh
$ ./gradlew concepts
Starting a Gradle Daemon (subsequent builds will be faster)

> Task :concepts
Performing an inventory of concepts...
Scanned 76 modules and 90 submodules.
Catalogued 1412 concepts in file `./output/concepts.csv`.
Done.

BUILD SUCCESSFUL in 8s
```

Note that this requires the Developer setup of Synthea - see [[Developer Setup and Running]] for setup instructions.
On Windows run `gradlew.bat concepts` instead.

## Does Synthea have data in format ___ ?
Synthea by default supports the following formats:

 - [HL7® FHIR®](https://github.com/synthetichealth/synthea/wiki/HL7-FHIR)
   - Versions: R4, STU3, DSTU2
 - C-CDA
 - [CPCDS](https://github.com/synthetichealth/synthea/wiki/CPCDS-Export)
 - [BFD RIF](https://github.com/synthetichealth/synthea/wiki/BFD-RIF-Export)
 - [CSV](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)
 - [JSON](https://github.com/synthetichealth/synthea/wiki/JSON-Export)
 - Text



If your format of interest is not already included, you have a few options:
1. Convert data from one of the other formats. 
    - If the concept of "translation from one format to another" is relevant to your use case, you may want to start with one of the industry standard formats: FHIR, CCDA, etc
    - Otherwise, the CSV and JSON formats are Synthea-specific and intended to be broadly applicable to most use cases. The JSON export in particular includes additional pieces of data used in the simulation which are not exported in other formats.
industry standard formats (FHIR, CCDA, etc). 
2. Fork the repository and add your own exporter class.
3. New: write your exporter as a standalone project with the appropriate structure, and create a JAR to use with Synthea. See [[Custom Exporters]] for more information.



## Does Synthea have data for region ___ ?
Synthea by default includes demographic data for the entire USA, and if not otherwise specified will generate data for only the state of Massachusetts.

( link to synthea-international)

## How can I generate data for the entire US?
Synthea only supports generating data for one US state at a time.

You can specify a different state and/or city on the command line (see [Basic Setup and Running](https://github.com/synthetichealth/synthea/wiki/Basic-Setup-and-Running)). You can also replace the demographics (see [Other Areas](https://github.com/synthetichealth/synthea/wiki/Other-Areas), [Demographics for Other Areas](https://github.com/synthetichealth/synthea/wiki/Demographics-for-Other-Areas), and related wiki articles).

If you want to run multiple states, we recommend that users write a script that simply executes Synthea multiple times for each state desired. 
For example, generating a population at 1/1000 scale of the entire US:
```sh
./run_synthea -p 5024 Alabama
./run_synthea -p 733 Alaska
./run_synthea -p 7151 Arizona
./run_synthea -p 3011 Arkansas
...
```

## How do I use Synthea to produce data for my FHIR Implementation Guide?

## How do I get only data for a certain condition of interest?
There are three basic approaches to getting data focused on a single condition (or other criteria) of interest:

1. Use a [Keep Module](https://github.com/synthetichealth/synthea/wiki/Keep-Patients-Module)
    - A [Keep Module](https://github.com/synthetichealth/synthea/wiki/Keep-Patients-Module) is a specialized type of Synthea module, used to filter patients out of the simulation. ("Only keep patients matching these criteria.") Keep Modules are constructed using the module builder, which allows for arbitrarily complex logic. Eg. "Keep patients with an active condition of diabetes", "keep patients with an observed HbA1c > 6.5", "Keep patients with one of the following 3 allergies", etc...
2. Post-process the data to filter to only data of interest
    - Synthea does not provide a built-in filtering capability, but using other scripting languages such as Python make it easy to read in patient data and filter (or otherwise post-process) the data however you like
3. Only run the module of interest. 
    - Do not do this. We mention this option only to point out that we strongly recommend against it for multiple reasons.