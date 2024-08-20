# 2024-06-14 DFG Fachsystematik - Shared Notes

## Participants
  - Susanne Arndt
  - Dorothea Iglezakis
  - Jakob Voß
  - Karoline Weinspach
  - Sarbani Roy
  - Imma Hinrichs
  - Andre Castro
  - Linnaea Söhn

> Poll for follow-up meeting in August: https://terminplaner6.dfn.de/p/0a1196a4ecca33195a0f4b6a233f7b57-772060

## Use Cases

- Doro/ Imma: use at DaRUS (RD repository), example dataset: https://darus.uni-stuttgart.de/dataset.xhtml?persistentId=doi:10.18419/darus-4135
    - would like to have: versioned IRIs for easy migration
    - resolution on term level 

- VZG Version used for instance in Cocoda Mapping tool. By now there are [577 mappings from DFG classes to other classes](https://coli-conc.gbv.de/cocoda/app/?search=%7B%22fromScheme%22%3A%22DFG%22%2C%22cardinality%22%3A%221-to-n%22%2C%22order%22%3A%22desc%22%7D)

- There is yet another form of the classification at https://www.entitree.com/factgrid/de/DFG-Fachsystematik/Q720246 from FactGrid (to be?) used in NFDI4Culture

## Distributions of DFG Fachsystematik 
### SKOS version (VZG)
- cf. https://github.com/gbv/jskos-data/tree/master/dfg
- VZG creates SKOS version based on manually created tabular version
  - See https://github.com/gbv/jskos-data/tree/master/dfg
  - CSV files look like this: https://github.com/gbv/jskos-data/blob/master/dfg/dfg-2020.concepts.csv

### SKOS version (UBS)
- cf. https://github.com/Sarbani-Roy/keyword_vocab/tree/master/vocab_from_ttl
- conversion from manually (?) created csv file based on DFG pdfs of the subject classification


### Ontology version (TIB)
- cf. https://github.com/tibonto/DFG-Fachsystematik-Ontology
- TIB creates ontology version via script based on manually created and cleaned up csv file based on two Excel spreadsheets that are provided by DFG
- problematic: if Excel file base from DFG is slightly altered, script won't parse any longer
- csv-file generation is rather implicit, not mentioned on repo

## Strategic Aspects
- namespaces for DFG Subject classifications should resolve to different versions and on term-level
- if several distributions with their own namespaces happen to exist, they should be aligned via mappings
- we should check, whether the ontology version can be abandoned on favor of VZG's SKOS distribution
- if ontology version is abandoned, URIs from VZG should be used by applicants of DFG Fachsystematik
- older and newer versions of DFG Fachsystematik should be mapped to each other
- versioning and mapping between SKOS distributions should be done with cocoda mapping tool

## Tasks

### SKOS distribution @VZG
- VZG will create SKOS version from 2024-2028 version until approximately end of July in one file in rdf+xml serialization > OLS fetches vocabs from single URI that should point to the whole vocab or at least a file that does importing

### Mappings between versions
- Doro, Linnaea, Sarbani will start working on mappings between versions

### Ontology distribution @TIB
- TIB will try to integrate SKOS version from VZG > depending on this, ontology version might be abandoned
- reason for keeping the ontology version:
    - classification should be bilingual > standard ways of modelling multilingual labels in SKOS is not well supported by OLS, instead different approach is followed for the sake of OLS
        ```
        dfgfo:101-01 a owl:Class ;
        rdfs:label "Prehistory and World Archaeology"@en ;
        rdfs:subClassOf dfgfo:101 ;
        skos:altLabel "Ur- und Frühgeschichte (weltweit)"@de .
        ```
    - individual hierarchy based on skos:broader/ skos:narrower in OLS-instance at TIB is still a draft 
- if ontology version will be maintained, tasks in the TIB repo will be adressed:
    - DFG Excel to csv file generation documentation (@Andre) > the scripts suggest that they can be applied to any version of DFG Excel files, but due to irregularities, this is not the case > the Excel files need to be transformed and cleaned up, so that they can be parsed by the scripts; these tasks are not described on the repo: https://github.com/tibonto/DFG-Fachsystematik-Ontology/issues/14 > CSV_convertion.md
  - simplification of csv parsing: https://github.com/tibonto/DFG-Fachsystematik-Ontology/issues/5
  - https://github.com/tibonto/DFG-Fachsystematik-Ontology/tree/13-versioning-the-dfg-fachsystematik
  - update Readme: images, links to resources, etc.
  - register purl or w3id > update script accordingly
  - URIs for versions
  - term level resolvability, target should be html landing page, if feasible importable rdf+xml on term-level
  - modify robot test: https://github.com/tibonto/DFG-Fachsystematik-Ontology/issues/15
  - update metadata file: what things need to change in metadata file (description, title, contributors, etc.)? (see https://github.com/tibonto/DFG-Fachsystematik-Ontology/issues/10)
  - alignment to SKOS version https://github.com/tibonto/DFG-Fachsystematik-Ontology/issues/17
  - mappings between versions and other distributions
  - integration of new version at TIB Terminology service
  - **admin open tasks**:
      - Susanne: get admin rights over repository
  - git workflow
      - issue branches - are merged to developlement-branch
      - work towards Milestone > publication release of 2024-2028
      - enable repo access for other participants of this meeting, if required
      - github accounts:
          - [please add]
      - suggestion: maybe add CFF file to repo (not really needed)

### Use-case descriptions (NOT Important, maybe later)
- write down as we find out about them
- from the terminology maintainers: where the terminologies are used, by whom, for what
- maybe also list it at the repos of the distributions?



# 2024-08-07 Update / prep w3id
Darus requirements
- persistent term ID
- for each term version from any version of the vocabulary (2020-2024, 2024-2028)
- should resolve to human-readable UI/ term representation
- link to rdf not necessarily required, no content negotiation needed
- link to whole vocab not necessarily needed

w3id:
create dfgfo as root folder with Susanne, Jakob and Doro as maintainer
w3id.org/dfgfo/2020/

Targets:
- w3id.org/dfgfo/2024 -> ttl file for 2024 as whole

Local testing:
- install HTTP-Server (f.e. Apache), enable the modules mod_rewrite and mod_headers, add AllowOverwrite All in the directory specification of the root directory (here for example for /var/www/html)
```
<Directory /var/www/html>
    AllowOverride All
</Directory>
```

- start HTTP-Server on localhost (IntelliJ offers a function to show HTML files and handels .htacess files)
- use curl to test:  curl -s -H "Accept: text/html" https://localhost:80

# 2024-08-20

Participants: 

* works done at dfgfo
  * w3id for dfgfo
      * e.g. https://w3id.org/dfgfo/2020/44
      * specs at https://github.com/perma-id/w3id.org/tree/master/dfgfo
  * bug fixing
* works done at gbv
* open
  * alignments between dfg 2020 and 2024
  * alignments between dfgfo 2024 and dfg 2024 gbv
  * description of use cases at dfgfo