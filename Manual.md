# About
The maven-dependency-graph plugin generates a transitive dependency graph of a maven project. This can be helpful in identifying unnecessary and unwanted dependencies. 

The plugin generates a graphml file that can be viewed using a tool like www.yworks.com/products/yed

Below is a dependency graph of the plugin itself
[[example-graph.png]]

# Features
* Shows a graph of all compile time dependencies. Test scoped dependencies are not shown. 
* Since 1.1, provided scoped dependencies are included in the graph. They can be hidden by setting the showProvidedScope property to false in the plugin configuration. Hiding provided scope can be useful to only see dependencies that end up in your distribution (ear/war/zip). 
* If a selected version is not the same as the declared one, the link is annotated with the declared version. 
* The color of a node depends on the jar size. Big nodes are dark red. Allows to quickly see were big libraries are being used. 
* The size of each node is also included in it's label.

# Getting started
Generating a dependency graph should be as easy as

     mvn com.github.janssk1:maven-dependencygraph-plugin:1.0:graph

No modifications to your pom are required. The plugin does require that all dependencies of your project are in your local maven repository. So make sure your project is correctly setup before running the plugin.

You will still need a graphml editor to visualize/layout the graph. 