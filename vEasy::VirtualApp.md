Representation of a single VMware vSphere VirtualApp.

#####Inheritance

######Extends:

* [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)

_________

###new()

Constructor for [vEasy::VirtualApp](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualApp) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a VirtualApp or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualApp](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualApp) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::VirtualApp](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualApp) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::VirtualApp](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualApp) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

