Representation of a single VMware vSphere DistributedVirtualPortgroup.

#####Inheritance

######Extends:

* [vEasy::Network](https://github.com/aaremiz/vEasy/wiki/vEasy::Network)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getDistributedVirtualSwitch()](#getdistributedvirtualswitch)
* [getKey()](#getkey)

_________

###new()

Constructor for [vEasy::DistributedVirtualPortgroup](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualPortgroup) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a DistributedVirtualPortgroup or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualPortgroup](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualPortgroup) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::DistributedVirtualPortgroup](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualPortgroup) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getDistributedVirtualSwitch()

Returns reference to the [vEasy::DistributedVirtualSwitch](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualSwitch) object that is related to this DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualSwitch](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualSwitch) | Success | ref |

_________________________

###getKey()

Returns the UUID that identifies this DistributedVirtualPortgroup.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualPortgroup](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualPortgroup) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Success | UUID |

_________________________

