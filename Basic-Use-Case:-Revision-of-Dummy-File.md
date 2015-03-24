### What we focus

With the World Wide Web Consortium (W3C) published its PROVenance documents, the provenance community reached a significant milestone in 2013.  PROV was designed to suit Linked Data design principles, and publishing PROV as Linked Data offers great potential for distributed and uncoordinated discovery, access, and use of others’ information. Conversely, PROV can also benefit Linked Data by offering its consumers insight into how data came to be. Unfortunately, this paring of PROV with Linked Data has not yet been used widely, which prohibits all potential advantages to be discovered and adopted.

Additionally, in most current implementation of PROV-AQ (Access and Query), the representation of the resource is directly linked to its corresponding provenance, so that only the publisher of the resource is in control of which provenance information is provided. This type of solution gives rise to multiple issues, particularly when there are other parties involved in the PROV publication or downstream process. [1]

According to impediments of current implementation for PROV-AQ, our work aims to provide a technical foundation by developing PROV pingback Model for Komadu Provenance system [2] to bridge the gap between existing PROV systems and interconnected web of provenance and also take the responsibility over the provenance out of publishers to the PROV-Pings instance (and thus within the crowd). 

We utilize the Prizms system [3], which emerged from the need to create high quality Linked Data and has evolved into a Linked Data platform with replicability, reproducibility and transparency of its published data. Prizms provides consistent provenance capture, metadata description and hosting using many ETL processes. On the other hand, PROV pingback enables the establishment of forward-links, e.g. to get to know which resources are based on a certain resource or the usage of the resource after the resource left the publishers’ purview. It addresses the practical need for upstream parties to obtain provenance recorded by downstream parties such as data consumers and data curators based on the HTTP link head. It provides easy-to-use APIs to record provenance of downstream derivations such as revision, specialization and entity derivation. A sequence diagram for our implementation is as figure below.

In general, our work makes an attempt to build a PROV pingback model for Komadu Provenance system to connect existing provenance system with interconnected web of provenance and provide a technical model to involve downstream parties in the publication process of provenance and record forward provenance after the resource left originators’ purview. We believe this work will form an essential step towards a distributed web of data publications, where the provenance can be adopted more widely.

[1]. De Nies, T., Meusel, R., Ritze, D., Eckert, K., Dimou, A., De Vocht, L., Verborgh, R., Mannens, E., and Van de Walle, R. DEMO: A Lightweight Provenance Pingback and Query Service for Web Publications. 5th Intl. Provenance and Annotation Workshop (IPAW), 2014

[2]. Beth Plale, Isuru Suriarachchi, Quan Zhou, and Devarshi GhoshalKomadu. Provenance Collection tool (Version 1.0). Available from http://d2i.indiana.edu/provenance_komadu

[3]. Timothy Lebo, Patrick West, and Deborah L. McGuinness. Walking into the Future with PROV Pingback : An Application to OPeNDAP using Prizms. 5th Intl. Provenance and Annotation Workshop (IPAW), 2014

#### Sequence diagram

The following activity diagram illustrates the interactions between an Komadu+Komadu-Pingback-Server[pingback] and one of its clients.

<a href="https://github.com/Gabriel-Zhou/Komadu-Pingback/blob/master/docs/sequenceDiagram.png">
   <img src="https://github.com/Gabriel-Zhou/Komadu-Pingback/blob/master/docs/sequenceDiagram.png"
        alt="sequence diagram for interactions between Komadu+Komadu-Pingback-Server and one of its clients"
        width="700"/>
</a>

#### Querying of the Dummy file

The client can send query of the dummy file with the request: 
http://localhost:8080/Komadu-Pingback-Server/query/entity?serviceURI=http://localhost:8080/axis2/services/KomaduService&queryURI=file://foo/bar/data6.txt_7400

Through this query, the client specify two important parameters which are specified in PROV-AQ documents:

1/ serviceURI -- the URI of a provenance query service.

2/ queryURI -- or called target-URI; a URI denoting a resource (including any constrained resource), and which identifies that resource for the purpose of expressing provenance. Such a resource is typically an entity in the sense of [PROV-DM], but may be something else described by provenance records, such as an activity.

That request returns HTTP Header:

```
HTTP/1.1 200 OK
Link: <http://localhost:8080/Komadu-Pingback-Server/source/komadu/dataset/pingback/version/20150324-ce61bd41-8053-4c18-abff-4c7d10a9f3fa>;
rel="http://www.w3.org/ns/prov#has_provenance";
anchor="http://localhost:8080/Komadu-Pingback-Server/source/komadu/dataset/pingback/version/20150324-ce61bd41-8053-4c18-abff-4c7d10a9f3fa/response";
Link: <http://localhost:8080/Komadu-Pingback-Server/prov-pingback/20150324-ce61bd41-8053-4c18-abff-4c7d10a9f3fa/mykey>;
rel="http://www.w3.org/ns/prov#pingback";
```

The response includes two links:

1/ Provenance-URI: a URI denoting some provenance record.
In this case, the client can view the provenance with 
```
http://localhost:8080/Komadu-Pingback-Server/source/komadu/dataset/pingback/version/20150324-ce61bd41-8053-4c18-abff-4c7d10a9f3fa/response
```

2/ Pingback-URI: the URI of a provenance pingback service that can receive references to additional provenance related to an entity.
In this case which is:
```
http://localhost:8080/Komadu-Pingback-Server/prov-pingback/20150324-ce61bd41-8053-4c18-abff-4c7d10a9f3fa/mykey
```

#### The client's derivation: revision of dummy file

Client can update the dummy file and create a new revised file for example file://foo/bar/revision_data6.txt_7400

and then, the client reports this revision provenance back to Komadu with the following request:

```
http://localhost:8080/Komadu-Pingback-Server/prov-pingback/20150324-ce61bd41-8053-4c18-abff-4c7d10a9f3fa/mykey/revision?derivationURI=file://foo/bar/revision_data6.txt_7400&agentDN=quzhou
```

In this request, the client specifies parameters as:

1/ Pingback-URI
```
http://localhost:8080/Komadu-Pingback-Server/prov-pingback/20150324-ce61bd41-8053-4c18-abff-4c7d10a9f3fa/mykey
```
The client posts the revision provenance to the pingback-URI to indicate references to forward provenance related to the target entity.

2/ derivation-URI
```
file://foo/bar/revision_data6.txt_7400
```
The client specifies the URI for the revised entity;

3/ agentDN
This parameter indicates which agent performed the revision operation on the target entity.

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