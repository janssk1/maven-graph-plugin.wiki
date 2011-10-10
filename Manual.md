# About
The maven-dependency-graph plugin generates a transitive dependency graph of a maven project. This can be helpful in identifying unnecessary and unwanted dependencies. 

The plugin generates a graphml file that can be viewed using a tool like www.yworks.com/products/yed

Below is a dependency graph of the plugin itself
[[example-graph.png]]

# Getting started
Once the plugin is uploaded in the standard mvn repo (should be soon), getting a graph should be as easy as

     mvn com.github.janssk1:maven-dependencygraph-plugin:1.0:graph

No modifications of your pom are required, but you could do so if you want to have a shorter command line to remember. 
