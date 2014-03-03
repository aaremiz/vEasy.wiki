Representation of a single VMware vSphere DistributedVirtualSwitch.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/aaremiz/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getUuid()](#getuuid)

_________

###new()

Constructor for [vEasy::DistributedVirtualSwitch](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a DistributedVirtualSwitch or the name of the Entity. | Entity identification info | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::DistributedVirtualSwitch](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualSwitch) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::DistributedVirtualSwitch](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualSwitch) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the fuction call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getUuid()

Returns the UUID of the DistributedVirtualSwitch.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::DistributedVirtualSwitch](https://github.com/aaremiz/vEasy/wiki/vEasy::DistributedVirtualSwitch) to make the fuction call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string |  | UUID |

_________________________

