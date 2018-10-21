# Plugin Architecture

Content
* [Background](#background)

### Background 
Goal of this page is to give a few proposals how new oxauth/oxtrust architecture may look to push discussion forward.

## Proposal 1 : static load with Weld

Weld is the reference implementation of CDI (Contexts and Dependency Injection for the Java EE Platform) 

A portable extension may integrate with the container by:
* Providing its own beans, interceptors and decorators to the container
* Injecting dependencies into its own objects using the dependency injection service
* Providing a context implementation for a custom scope
* Augmenting or overriding the annotation-based metadata with metadata from some other source

## Proposal 2 : dynamic load

## Proposal 3 : dynamic load with own implementation 