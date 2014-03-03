Representation of a single VMware vSphere Datastore Cluster.

#####Inheritance

######Extends:

* [vEasy::Folder](https://github.com/aaremiz/vEasy/wiki/vEasy::Folder)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)

_________

###new()

Constructor for [vEasy::StoragePod](https://github.com/aaremiz/vEasy/wiki/vEasy::StoragePod) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a StoragePod or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::StoragePod](https://github.com/aaremiz/vEasy/wiki/vEasy::StoragePod) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::StoragePod](https://github.com/aaremiz/vEasy/wiki/vEasy::StoragePod) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::StoragePod](https://github.com/aaremiz/vEasy/wiki/vEasy::StoragePod) to make the fuction call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

