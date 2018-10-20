## The background 
Goal of this page is to give a few proposals how new oxauth/oxtrust architecture may look to push discussion forward.

# Plugin Architecture

## Proposal 1 : static load

A portable extension may integrate with the container by:
* Providing its own beans, interceptors and decorators to the container
* Injecting dependencies into its own objects using the dependency injection service
* Providing a context implementation for a custom scope
* Augmenting or overriding the annotation-based metadata with metadata from some other source

## Proposal 2 : dynamic load

## Proposal 3 : dynamic load with own implementation 