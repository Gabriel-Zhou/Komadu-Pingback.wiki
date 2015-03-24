### What we focus

With the World Wide Web Consortium (W3C) published its PROVenance documents, the provenance community reached a significant milestone in 2013.  PROV was designed to suit Linked Data design principles, and publishing PROV as Linked Data offers great potential for distributed and uncoordinated discovery, access, and use of others’ information. Conversely, PROV can also benefit Linked Data by offering its consumers insight into how data came to be. Unfortunately, this paring of PROV with Linked Data has not yet been used widely, which prohibits all potential advantages to be discovered and adopted.

Additionally, in most current implementation of PROV-AQ (Access and Query), the representation of the resource is directly linked to its corresponding provenance, so that only the publisher of the resource is in control of which provenance information is provided. This type of solution gives rise to multiple issues, particularly when there are other parties involved in the PROV publication or downstream process. [1]

According to impediments of current implementation for PROV-AQ, our work aims to provide a technical foundation by developing PROV pingback Model for Komadu Provenance system [2] to bridge the gap between existing PROV systems and interconnected web of provenance and also take the responsibility over the provenance out of publishers to the PROV-Pings instance (and thus within the crowd). 

We utilize the Prizms system [3], which emerged from the need to create high quality Linked Data and has evolved into a Linked Data platform with replicability, reproducibility and transparency of its published data. Prizms provides consistent provenance capture, metadata description and hosting using many ETL processes. On the other hand, PROV pingback enables the establishment of forward-links, e.g. to get to know which resources are based on a certain resource or the usage of the resource after the resource left the publishers’ purview. It addresses the practical need for upstream parties to obtain provenance recorded by downstream parties such as data consumers and data curators based on the HTTP link head. It provides easy-to-use APIs to record provenance of downstream derivations such as revision, specialization and entity derivation. A sequence diagram for our implementation is as Fig. 1.

In general, our work makes an attempt to build a PROV pingback model for Komadu Provenance system to connect existing provenance system with interconnected web of provenance and provide a technical model to involve downstream parties in the publication process of provenance and record forward provenance after the resource left originators’ purview. We believe this work will form an essential step towards a distributed web of data publications, where the provenance can be adopted more widely.

[1]. De Nies, T., Meusel, R., Ritze, D., Eckert, K., Dimou, A., De Vocht, L., Verborgh, R., Mannens, E., and Van de Walle, R. DEMO: A Lightweight Provenance Pingback and Query Service for Web Publications. 5th Intl. Provenance and Annotation Workshop (IPAW), 2014

[2]. Beth Plale, Isuru Suriarachchi, Quan Zhou, and Devarshi GhoshalKomadu. Provenance Collection tool (Version 1.0). Available from http://d2i.indiana.edu/provenance_komadu

[3]. Timothy Lebo, Patrick West, and Deborah L. McGuinness. Walking into the Future with PROV Pingback : An Application to OPeNDAP using Prizms. 5th Intl. Provenance and Annotation Workshop (IPAW), 2014

#### Sequence diagram

The following activity diagram illustrates the interactions between an OPeNDAP+PROV [pingback] server and one of its clients.

<a href="https://raw.github.com/tetherless-world/opendap/master/doc/disneyland.pdf">
   <img src="https://raw.github.com/tetherless-world/opendap/master/doc/disneyland.png"
        alt="sequence diagram for provenance of Disneyland LiDAR"
        width="700"/>
</a>

#### PROV diagram

The following diagram shows a PROV representation of the OPeNDAP request used in this use case.

<a href="https://raw.github.com/tetherless-world/opendap/master/doc/disneyland-prov.pdf">
   <img src="https://raw.github.com/tetherless-world/opendap/master/doc/disneyland-prov.png"
        width="500"/>
</a>
#### Publishing the USGS LAS LiDAR as NetCDF-4 (aka HDF5) in OPeNDAP

[libLAS](http://www.liblas.org/download.html) is a set of tools to work with the [[LAS]] format, which is how USGS provides its LiDAR at http://earthexplorer.usgs.gov. Getting the LiDAR from USGS is kind of convoluted, but the example that we're using came from [CA_OrangeCo_2011_metadata.zip](http://dds.cr.usgs.gov/lidar/CA/2011/CA_OrangeCo_2011/metadata/CA_OrangeCo_2011_metadata.zip).

Let's grab it, remember where we got it from, and serve it in OPeNDAP at http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/disneyland :

```
lebot@opendap:$ cd /opt/opendap/branch/share/hyrax/ipaw2014
lebot@opendap:$ mkdir disneyland; cd disneyland
lebot@opendap:$ pcurl.sh http://dds.cr.usgs.gov/lidar/CA/2011/CA_OrangeCo_2011/metadata/CA_OrangeCo_2011_metadata.zip
lebot@opendap:$ l
total 24956
-rw-r--r-- 1 lebot tw     6106 2014-01-31 16:27 CA_OrangeCo_2011_metadata.zip.prov.ttl
-rw-r--r-- 1 lebot tw 25544901 2014-01-31 16:27 CA_OrangeCo_2011_metadata.zip

lebot@opendap:$ punzip.sh CA_OrangeCo_2011_metadata.zip
...
```

We can see the attributes available on the first point in the file:

```
libLAS-1.7.0/lasinfo CA_OrangeCo_2011_000402.las -p 0
---------------------------------------------------------
  X: 			414160.250000
  Y: 			3742079.060000
  Z: 			58.960000
  Time: 		8715464.691142
  Return Number: 	1
  Return Count: 	1
  Flightline Edge: 	0
  Intensity: 		91
  Scan Direction: 	0
  Scan Angle Rank: 	-18
  Classification: 	Unclassified
         witheld: 	false
        keypoint: 	false
       synthetic: 	false
  RGB Color: 		0 0 0
---------------------------------------------------------
```

LAS is binary, but it can be transformed to text with "las2txt":

```
libLAS-1.7.0/las2txt -i CA_OrangeCo_2011_000402.las -o CA_OrangeCo_2011_000402.txt --delimiter " " --parse xyziC
...
414783.24 3741669.72 40.32 26 Water
414782.09 3741669.31 40.44 3 Water
414782.73 3741670.04 40.40 10 Water
414782.03 3741670.63 40.28 26 Water
414781.51 3741671.03 40.34 22 Water
...
```

OPeNDAP doesn't support the [[LAS]] format, so we'll stuff it into [[NetCDF]]-4, which is [[HDF5]] compliant: [CA_OrangeCo_2011_000402.txt.cdl.nc.html](http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/disneyland/CA_OrangeCo_2011_000402.txt.cdl.nc.html). The following shows [an example CDL](https://github.com/tetherless-world/opendap/blob/master/data/source/usgs-gov/earthexplorer/version/disneyland-2014-Jan-31/manual/CA_OrangeCo_2011_000402.sample.cdl) for five of the data points. For our use case, we're pretending that we don't know what category each point is (e.g., water, ground). Here, we pretend that separate individuals derive those conclusions on their own "downstream" from the original source, and pingback their results.

```
netcdf disneyland_lidar {

dimensions:
   point = 5 ;

variables:
   float northing(point) ;
      northing:units = "UTM meters; zone 11" ;
   float easting(point) ;
      easting:units = "UTM meters; zone 11" ;
   float altitude(point) ;
      altitude:units = "?" ;
   float intensity(point) ;
      intensity:units = "?" ;
   int category(point) ;

data:
   northing = 414783.24, 414782.09, 414782.73, 414782.03, 414781.51 ;
   easting = 3741669.72, 3741669.31, 3741670.04, 3741670.63, 3741671.03 ;
   altitude = 40.32, 40.44, 40.40, 40.28, 40.34 ;
   intensity = 26, 3, 10, 26, 22 ;
   category = 0, 0, 0, 0, 0 ;
}
```

#### Requesting a portion of the LiDAR file

Then, a client can request a portion with the request: http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/disneyland/CA_OrangeCo_2011_000402.txt.cdl.nc.ascii?northing[730241],easting[730241],altitude[730241],intensity[730241],category[730241]. This subset isn't very interesting, since we're only getting the 7th data point in the series of points. It would be more interesting to select all uncategorized data points, but the current organization of our NetCDF file doesn't support that. This problem is more with OPeNDAP+NetCDF and not the provenance of OPeNDAP requests, so we'll look over this for now.

That request returns HTTP Header:

```
HTTP/1.1 200 OK
Link: <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12>;
  rel="http://www.w3.org/ns/prov#has_provenance";
  anchor="http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12/response"
Link: <http://opendap.tw.rpi.edu/prov-pingback/20140304-1393967542-ab12/mykey>;
  rel="http://www.w3.org/ns/prov#pingback";
```

Resolve [issue 32](https://github.com/tetherless-world/opendap/issues/32) to shorten the duration that the has_provenance link 404s before it 200s. 

#### OPeNDAP's provenance recording of the request

```
$ cd /home/prizms/prizms/opendap/data/source/us/opendap-prov/version
$ ls
drwxr-xr-x 4 prizms prizms 4096 2014-02-03 19:43 20140304-1393967542-ab12

$ cat 20140304-1393967542-ab12/source/opendap-provenance.ttl 
@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#>.
@prefix dcterms: <http://purl.org/dc/terms/>.
@prefix foaf:    <http://xmlns.com/foaf/0.1/>.
@prefix prov:    <http://www.w3.org/ns/prov#>.
@prefix pml:     <http://provenanceweb.org/ns/pml#>.

@base <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12/>.

<data-dds/1> a prov:Entity;
   dcterms:format <https://github.com/tetherless-world/opendap/issues/45#datadds>;
.
<used/1> a prov:Entity;
   rdfs:label "container name: /opt/opendap/branch/share/hyrax//ipaw2014/disneyland/CA_OrangeCo_2011_000402.txt.cdl.nc";
   prov:specializationOf <http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/disneyland/CA_OrangeCo_2011_000402.txt.cdl.nc>;
   rdfs:comment " container type: stream";
   dcterms:format <https://github.com/tetherless-world/opendap/wiki/OPeNDAP-Vocabulary#wiki-abstract-netcdf>;
.

<data-dds/1> prov:wasDerivedFrom <used/1>;
.

<load/1> a prov:Activity;
         prov:wasAssociatedWith <http://opendap.tw.rpi.edu/id/component/netcdf_handler>;
         prov:used <used/1>;
         prov:generated <data-dds/1>;
.

<constraining> a prov:Activity;
   prov:wasAssociatedWith <http://opendap.tw.rpi.edu/id/component/dap_module>;
   prov:qualifiedAssociation <constraining/association>;
   prov:used <data-dds/1>;
   prov:generated <response/data-dds>;
.

<constraining/association>;
   a prov:Association;
   prov:hadPlan <used/1/constraint>;
.

<response/data-dds> a prov:Entity;
   dcterms:format <https://github.com/tetherless-world/opendap/issues/45#datadds>;
.

<transform> a prov:Activity;
   prov:wasAssociatedWith <http://opendap.tw.rpi.edu/id/component/ascii>;
   prov:used <response/data-dds>;
   prov:generated <response>;
.

<response> a prov:Entity;
   foaf:isPrimaryTopicOf <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12>;
   rdfs:comment "Action: stream";
   prov:wasDerivedFrom <used/1>;
   prov:specializationOf <http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/disneyland/CA_OrangeCo_2011_000402.txt.cdl.nc>;
   dcterms:format <http://provenanceweb.org/format/mime/text/plain>;
.
```

Prizms' [cron](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-cron.sh#L177) uses "[cr-publish.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-publish.sh#L129) --idempotent" to invoke the [custom publish trigger](https://github.com/tetherless-world/opendap/blob/master/data/source/us/opendap-prov/version/publish.sh) for the dataset `opendap-prov`. Once the custom publishing trigger finishes, the provenance records are available as Linked Data (The URI for the dataset containing the provenance of the request is http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12).

```
$ curl -H "Accept: text/turtle" -L http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12 
...
<http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12>
    dcterms:modified "2014-02-03T19:43:27Z"^^xsd:dateTime ;
    conversion:base_uri "http://opendap.tw.rpi.edu" ;
    conversion:dataset_identifier "opendap-prov" ;
    conversion:source_identifier "us" ;
    conversion:version_identifier "20140304-1393967542-ab12" ;
    void:dataDump <http://opendap.tw.rpi.edu/source/us/file/opendap-prov/version/20140304-1393967542-ab12/conversion/us-opendap-prov-20140304-1393967542-ab12.ttl> ;
    a conversion:VersionedDataset, void:Dataset .
...
```

The [void:dataDump link](http://opendap.tw.rpi.edu/source/us/file/opendap-prov/version/20140304-1393967542-ab12/conversion/us-opendap-prov-20140304-1393967542-ab12.ttl) allows the consumer to get to the prov records themselves, and TODO: a void:sparqlEndpoint or dcat:distribution to an sd:Service for that file loaded in http://opendap.tw.rpi.edu/sparql.

#### The client's derivation: categorizing the point as water

Client downloads a point to 730241.txt:

```
$ cd source/provenanceweb/opendap-disneyland/version/2014-Mar-03/source
$ pcurl.sh 'http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/disneyland/CA_OrangeCo_2011_000402.txt.cdl.nc.ascii?northing%5B730241%5D,easting%5B730241%5D,altitude%5B730241%5D,intensity%5B730241%5D,category%5B730241%5D' -n 730241 -e txt
$ ls
730241.txt  730241.txt.prov.ttl
```

and creates 730241.cdl to categorize the point as "Water", the provenance of this is at [730241.cdl.prov.ttl](http://provenanceweb.org/source/provenanceweb/file/opendap-disneyland/version/2014-Feb-03/manual/730241.cdl.prov.ttl), and the client reports this provenance back to opendap.tw.

```
curl --data-urlencode provenance=http://provenanceweb.org/source/provenanceweb/file/opendap-disneyland/version/2014-Feb-03/manual/730241.cdl.prov.ttl http://opendap.tw.rpi.edu/prov-pingback/20140304-1393967542-ab12/mykey
```

#### The client's derivation: rendering the LiDAR as an image

```
$ cd source/provenanceweb/opendap-disneyland/version/2014-Mar-04/manual
$ pcurl.sh https://github.com/tetherless-world/opendap/raw/master/data/source/usgs-gov/earthexplorer/version/disneyland-2014-Jan-31/manual/CA_OrangeCo_2011_000402.png
$ ls
CA_OrangeCo_2011_000402.png  CA_OrangeCo_2011_000402.png.prov.ttl
$ cd ../; 
$ cr-droid.sh manual/CA_OrangeCo_2011_000402.png > manual/cr-droid.ttl
$ cr-droid.sh source/730241.txt                  > source/cr-droid.ttl
$ justify.sh source/730241.txt manual/CA_OrangeCo_2011_000402.png rendered
$ cr-publish.sh source/730241.txt* manual/CA_OrangeCo_2011_000402.png* */cr-droid.ttl
```

Dataset available as data dump [provenanceweb-opendap-disneyland-2014-Mar-04.ttl.gz](http://provenanceweb.org/source/provenanceweb/file/opendap-disneyland/version/2014-Mar-04/conversion/provenanceweb-opendap-disneyland-2014-Mar-04.ttl.gz)  the client reports this provenance back to opendap.tw.

```
curl --data-urlencode provenance=http://provenanceweb.org/source/provenanceweb/file/opendap-disneyland/version/2014-Mar-04/conversion/provenanceweb-opendap-disneyland-2014-Mar-04.ttl.gz http://opendap.tw.rpi.edu/prov-pingback/20140304-1393967542-ab12/mykey
```

#### Prizms accepts the client's PROV pingback

On the server, we see the access metadata and can retrieve it.

```
$ cd /home/prizms/prizms/opendap/data/source/provenanceweb-org/prov-pingback/version
$ ls
drwxr-xr-x 2 prizms prizms 4096 2014-02-03 20:32 20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10
$ ls 20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10/access.ttl
$ cd 20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10
$ cr-retrieve.sh -w
```

__access.ttl__ contains:

```
@prefix rdfs:       <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:       <http://xmlns.com/foaf/0.1/> .
@prefix conversion: <http://purl.org/twc/vocab/conversion/> .
@prefix dcat:       <http://www.w3.org/ns/dcat#> .
@prefix void:       <http://rdfs.org/ns/void#> .
@prefix nfo:        <http://www.semanticdesktop.org/ontologies/nfo/#> .
@prefix prov:       <http://www.w3.org/ns/prov#> .
@prefix datafaqs:   <http://purl.org/twc/vocab/datafaqs#> .
@prefix :           <http://opendap.tw.rpi.edu/id/> .

<http://opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10>
   a void:Dataset, dcat:Dataset, conversion:PingbackDataset;
   conversion:source_identifier  "provenanceweb-org";
   conversion:dataset_identifier "prov-pingback";
   prov:wasDerivedFrom <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12>;
   prov:wasDerivedFrom :download_d99a2dbf06b7d1e7cf6faf7e9720fd10;
.

:download_d99a2dbf06b7d1e7cf6faf7e9720fd10
   a dcat:Distribution;
   dcat:downloadURL <http://provenanceweb.org/source/provenanceweb/file/opendap-disneyland/version/2014-Mar-04/conversion/provenanceweb-opendap-disneyland-2014-Mar-04.ttl.gz>;
.
```

The access.ttl includes `prov:wasDerivedFrom <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12/response>` to point back to the request that the client made.

#### Retrieving, verifying, and publishing the PROV pingback

The access.ttl file is a trigger for Prizms to retrieve it, which is done by cron with `cr-retrieve.sh -w --skip-if-exists`:

```
$ cd /home/prizms/prizms/opendap/data/source/provenanceweb-org/prov-pingback/version
$ cr-retrieve.sh -w --skip-if-exists
$ ls 20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10/source
provenanceweb-opendap-disneyland-2014-Mar-04.ttl.gz
provenanceweb-opendap-disneyland-2014-Mar-04.ttl.gz.prov.ttl
provenanceweb-opendap-disneyland-2014-Mar-04.ttl
provenanceweb-opendap-disneyland-2014-Mar-04.ttl.prov.ttl
cr-droid.ttl
```

The [Secondary Derivative Dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Secondary-Derivative-Datasets) `pr-aggregate-pingbacks` 

```
prizms@opendap:~/prizms/opendap/data/source/us/pr-aggregate-pingbacks/version$ cr-retrieve.sh -w --skip-if-exists
```

So that it can be available as Linked Data (the dataset for the client's provenance has URI http://opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10):

```
curl -H "Accept: text/turtle" -L http://opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140304-1393967542-ab12-13ee2e4f64dffcc750356da9dcc9
<http://opendap.tw.rpi.edu/source/provenanceweb-org/dataset/prov-pingback/version/20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10>
   rdf:type ns2:VersionedDataset , ns0:Dataset ;                                       
   ns3:modified "2014-02-03T20:36:13Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> ;
   ns2:source_identifier "provenanceweb-org" ;
   ns2:version_identifier "20140304-1393967542-ab12-d99a2dbf06b7d1e7cf6faf7e9720fd10" ;
   ns2:base_uri "http://opendap.tw.rpi.edu" ;
   ns2:dataset_identifier "prov-pingback" .
```

```
prefix prov: <http://www.w3.org/ns/prov#>

select distinct ?derivation 
{
  ?derivation 
  (prov:wasDerivedFrom | prov:wasQuotedFrom | prov:wasRevisionOf | prov:hadPrimarySource)+ 
  <http://opendap.tw.rpi.edu/tomcat/opendap/ipaw2014/disneyland/CA_OrangeCo_2011_000402.txt.cdl.nc.ascii?northing%5B730241%5D,easting%5B730241%5D,altitude%5B730241%5D,intensity%5B730241%5D,category%5B730241%5D> .
}
```

http://opendap.tw.rpi.edu/sparql

```
prefix prov:    <http://www.w3.org/ns/prov#>
prefix dcterms: <http://purl.org/dc/terms/>
prefix foaf:    <http://xmlns.com/foaf/0.1/>

select distinct ?inputWWW ?client_copy ?client_derivation ?format ?formatL
where {
  ?response
    foaf:isPrimaryTopicOf <http://opendap.tw.rpi.edu/source/us/dataset/opendap-prov/version/20140304-1393967542-ab12>;
    prov:wasDerivedFrom ?input .

  ?input
    prov:specializationOf ?inputWWW .

  ?client_copy
    (prov:wasDerivedFrom | prov:wasQuotedFrom) ?inputWWW .

  ?client_derivation (prov:wasDerivedFrom | prov:wasQuotedFrom)+ ?client_copy .
  optional{
    ?client_derivation dcterms:format ?format 
                            optional {?format dcterms:title ?formatL}
  }
}
```
### What is next

* http://comlmaps.org/how-to/layers-and-resources/oceanographic-data/global-hycom-model describes a data processing that we could use for the next use case.

20140304-1393967542-ab12
d99a2dbf06b7d1e7cf6faf7e9720fd10