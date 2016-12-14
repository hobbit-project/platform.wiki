The system meta data file comprises meta data about the uploaded system that is needed by the Hobbit platform. 
The file contains the meta data as [RDF triples](https://www.w3.org/2001/sw/wiki/RDF) in the 
[Turtle format](https://www.w3.org/TR/turtle/). This article gives guidance how this meta 
data file can be created for a system called `"MyOwnSystem"`.

## Simple file

The simplest file defines only those information that are necessary to get the system running. First, we have to collect the necessary data:
* The system needs a unique identifier, i.e., a URI. In our example, we choose `http://www.example.org/exampleSystem/MyOwnSystem`. 
* The system needs a name (`"MyOwnSystem"`) and a short description (`"This is my own example system..."`).
* The name of the uploaded docker image is needed (`"git.project-hobbit.eu:4567/maxpower/mysystem"`).
* The URI of the benchmark API, the system implements (`http://benchmark.org/MyNewBenchmark/BenchmarkApi`, should be provided by the benchmark description page).

Our example file has the following content

```turtle
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix hobbit: <http://w3id.org/hobbit/vocab#> .

<http://www.example.org/exampleSystem/MyOwnSystem> a  hobbit:SystemInstance; 
	rdfs:label	"MyOwnSystem"@en;
	rdfs:comment	"This is my own system defined in a simple way"@en;
	hobbit:imageName "git.project-hobbit.eu:4567/maxpower/mysystem";
	hobbit:implementsApi <http://benchmark.org/MyNewBenchmark/BenchmarkApi> .
```

## Using parameters for a system

`"System"` is an instance of `"hobbit:System"` and is used to express the connection with the
single system instance `"MyOwnSystem"` that represent specific configurations of the system. 

Added `"hobbit:System"` instance at the example 

```turtle
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix hobbit: <http://w3id.org/hobbit/vocab#> .

<http://www.example.org/exampleSystem/MyOwnSystem> a  hobbit:SystemInstance; 
	rdfs:label	"MyOwnSystem"@en;
	rdfs:comment	"This is my own system defined in a simple way"@en;
	hobbit:imageName "git.project-hobbit.eu:4567/maxpower/mysystem";
	hobbit:implementsApi <http://benchmark.org/MyNewBenchmark/BenchmarkApi> ;
	hobbit:instanceOf <http://www.example.org/exampleSystem/System> .
	
<http://www.example.org/exampleSystem/System> a hobbit:System .
```


The definition of the `"hobbit:System"` can comprise the definition of the parameters of this configuration. 
These parameter properties can be used to add the values of the parameters to the single 
`"hobbit:SystemInstance"` entities. Thus, `"hobbit:SystemInstance"`  might have additional 
information about their configuration using the `"hobbit:hasParameter"` property.

A `"hobbit:hasParameter"` can be either a `"hobbit:ConfigurableParameter"` or a `hobbit:FeatureParameter"`.
An instance of a `"hobbit:ConfigurableParameter"` can define a default value. 
This can be helpful for inexperienced users to choose a good parameter value.
In contrast, an `hobbit:FeatureParameter"` instance can be created at runtime. 
This is helpful if a feature of a randomly generated dataset can not be determined before the experiment has been started.

We encourage the users to create parameters (configurable/feature). A single Docker image of a system can be started with different parameter values
due to different configurations provided from the `"hobbit:hasParameter"` property.

Added `"hobbit:hasParameter"` instance at the example 

```turtle
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix hobbit: <http://w3id.org/hobbit/vocab#> .

<http://www.example.org/exampleSystem/MyOwnSystem> a  hobbit:SystemInstance; 
	rdfs:label	"MyOwnSystem"@en;
	rdfs:comment	"This is my own system defined in a simple way"@en;
	hobbit:imageName "git.project-hobbit.eu:4567/maxpower/mysystem";
	hobbit:implementsApi <http://benchmark.org/MyNewBenchmark/BenchmarkApi> ;
	hobbit:instanceOf <http://www.example.org/exampleSystem/System> ;
	<http://www.example.org/exampleSystem/System#threshold> "0.7"^^xsd:float .
	
<http://www.example.org/exampleSystem/System> a hobbit:System ;
	hobbit:hasParameter <http://www.example.org/exampleSystem/System#threshold> .
	
<http://www.example.org/exampleSystem/System#threshold> a hobbit:FeatureParameter ;
	rdfs:label	"Feature Parameter of System"@en ;
	rdfs:comment	"Threshold parameter for System."@en ;
	rdfs:range	xsd:float .
```