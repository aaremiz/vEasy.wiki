Representation of a single VMware vSphere ResourcePool.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/aaremiz/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getMemoryLimit()](#getmemorylimit)
* [getMemoryReservation()](#getmemoryreservation)
* [getMemoryShares()](#getmemoryshares)
* [getMemorySharesLevel()](#getmemoryshareslevel)
* [isExpandableMemoryReservationEnabled()](#isexpandablememoryreservationenabled)
* [getTotalRuntimeMemoryUsage()](#gettotalruntimememoryusage)
* [getCpuLimit()](#getcpulimit)
* [getCpuReservation()](#getcpureservation)
* [getCpuShares()](#getcpushares)
* [getCpuSharesLevel()](#getcpushareslevel)
* [isExpandableCpuReservationEnabled()](#isexpandablecpureservationenabled)
* [getTotalRuntimeCpuUsage()](#gettotalruntimecpuusage)
* [getTotalAllocatedMemory()](#gettotalallocatedmemory)
* [getChildResourcePools()](#getchildresourcepools)
* [getVirtualMachines()](#getvirtualmachines)
* [getOwner()](#getowner)
* [checkIfChildResourcePoolExists()](#checkifchildresourcepoolexists)
* [createChildResourcePool()](#createchildresourcepool)
* [createVirtualMachine()](#createvirtualmachine)
* [createVirtualApp()](#createvirtualapp)
* [moveEntityToResourcePool()](#moveentitytoresourcepool)
* [configure()](#configure)
* [setMemoryLimit()](#setmemorylimit)
* [setMemoryReservation()](#setmemoryreservation)
* [setExpandableMemoryReservation()](#setexpandablememoryreservation)
* [enableExpandableMemoryReservation()](#enableexpandablememoryreservation)
* [disableExpandableMemoryReservation()](#disableexpandablememoryreservation)
* [setMemoryShares()](#setmemoryshares)
* [removeMemoryLimit()](#removememorylimit)
* [removeMemoryReservation()](#removememoryreservation)
* [setCpuLimit()](#setcpulimit)
* [setCpuReservation()](#setcpureservation)
* [setExpandableCpuReservation()](#setexpandablecpureservation)
* [enableExpandableCpuReservation()](#enableexpandablecpureservation)
* [disableExpandableCpuReservation()](#disableexpandablecpureservation)
* [setCpuShares()](#setcpushares)
* [removeCpuLimit()](#removecpulimit)
* [removeCpuReservation()](#removecpureservation)

_________

###new()

Constructor for [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Package name, Automatically set. | Yes |
| [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) | [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) object | Yes |
| ManagedObjectReference, view to a Network or the name of the Entity. | Entity identification info | Yes |
| string | Entity type, this is needed for inheritance only. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Network](https://github.com/aaremiz/vEasy/wiki/vEasy::Network) | Successfully created object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getMemoryLimit()

Returns the memory limit of the resourcepool in Megabytes (-1 if there is no limit).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| int | Failure | 0 |

_________________________

###getMemoryReservation()

Returns the memory reservation of the resourcepool in Megabytes.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| int | Failure | 0 |

_________________________

###getMemoryShares()

Returns the memory shares value of the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Shares value |  |
| int | Failure | 0 |

_________________________

###getMemorySharesLevel()

Returns the memory shares level of the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Shares level | custom/high/low/normal |
| int | Failure | 0 |

_________________________

###isExpandableMemoryReservationEnabled()

Checks if exandable memory reservation in enabled in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | True or false | true/false |

_________________________

###getTotalRuntimeMemoryUsage()

Returns the total runtime memory usage the running child VMs in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |

_________________________

###getCpuLimit()

Returns the CPU limit of the resource pool in Megahertz (-1 if there is no limit)

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |
| int | Failure | 0 |

_________________________

###getCpuReservation()

Returns the CPU reservation of the resource pool in Megahertz.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |
| int | Failure | 0 |

_________________________

###getCpuShares()

Returns the CPU shares value of the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Shares value |  |
| int | Failure | 0 |

_________________________

###getCpuSharesLevel()

Returns the CPU shares level of the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| string | Shares level | custom/high/low/normal |
| int | Failure | 0 |

_________________________

###isExpandableCpuReservationEnabled()

Checks if exandable CPU reservation in enabled in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| boolean | True or false | true/false |

_________________________

###getTotalRuntimeCpuUsage()

Returns the total CPU usage of the child VMs running in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |

_________________________

###getTotalAllocatedMemory()

Returns the total allocated memory amout of all VMs in the resource pool

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |
| int | Failure | 0 |

_________________________

###getChildResourcePools()

Returns child resource pools inside the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool)[] | Array reference to [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) objects. | ref |

_________________________

###getVirtualMachines()

Returns virtual machines inside the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine)[] | Array reference to [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine) objects. | ref |

_________________________

###getOwner()

Returns the cluster or host that owns this resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) | [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) object | ref |
| [vEasy::HostSystem](https://github.com/aaremiz/vEasy/wiki/vEasy::HostSystem) | [vEasy::HostSystem](https://github.com/aaremiz/vEasy/wiki/vEasy::HostSystem) object | ref |
| int | Failure | 0 |

_________________________

###checkIfChildResourcePoolExists()

Function that checks if child resource pool with particular name exist.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| string | ResourcePool name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) object | ref |
| int | Does not exist | 0 |

_________________________

###createChildResourcePool()

Creates a new child resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| string | ResourcePool name | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) object | ref |
| int | Does not exist | 0 |

_________________________

###createVirtualMachine()

Creates a new virtual machine in to the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| string | Name of the new VM | Yes |
| [vEasy::Folder](https://github.com/aaremiz/vEasy/wiki/vEasy::Folder) | [vEasy::Folder](https://github.com/aaremiz/vEasy/wiki/vEasy::Folder) where the VM should be placed. | Yes |
| [vEasy::Datastore](https://github.com/aaremiz/vEasy/wiki/vEasy::Datastore) | [vEasy::Datastore](https://github.com/aaremiz/vEasy/wiki/vEasy::Datastore) where the VM should be placed. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine) | [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine) object | ref |
| int | Failure | 0 |

_________________________

###createVirtualApp()

Creates a new VirtualApp under the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| string | Name of the new virtual app | Yes |
| [vEasy::Folder](https://github.com/aaremiz/vEasy/wiki/vEasy::Folder) | Folder where the virtual app should be placed. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualApp](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualApp) | Success: [vEasy::VirtualApp](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualApp) object. | ref |
| int | Failure | 0 |

_________________________

###moveEntityToResourcePool()

Moves entity into the resourcepool

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine)/[vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool)/[vEasy::VirtualApp](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualApp) | [vEasy::Entity](https://github.com/aaremiz/vEasy/wiki/vEasy::Entity) object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###configure()

Function used internally. Reconfigures the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| ResourceConfigSpec | vSphere API Object | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setMemoryLimit()

Sets memory limit value to the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| int | Limit in Megabytes | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setMemoryReservation()

Sets memory reservation value to the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| int | Reservation in Megabytes | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setExpandableMemoryReservation()



######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| enabled |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | self->configure($resource_spec) |
|  |  | 0 |

_________________________

###enableExpandableMemoryReservation()

Enables extendable memory reservation in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableExpandableMemoryReservation()

Disables extendable memory reservation in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setMemoryShares()

Sets memory shares to the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| custom/high/low/normal | Pre-defined levels or custom | Yes |
| int | Custom level value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###removeMemoryLimit()

Removes memory limit from the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###removeMemoryReservation()

Removes memory reservation from the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setCpuLimit()

Sets CPU limit to the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| int | Limit in Megahertz | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setCpuReservation()

Sets CPU reservation to the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| int | Reservation in Megahertz | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setExpandableCpuReservation()



######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| enabled |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | self->configure($resource_spec) |
|  |  | 0 |

_________________________

###enableExpandableCpuReservation()

Enables extendable CPU reservation in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###disableExpandableCpuReservation()

Disables extendable CPU reservation in the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###setCpuShares()

Sets CPU shares to the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |
| custom/high/low/normal | Pre-defined levels or custom | Yes |
| int | Custom level value | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###removeCpuLimit()

Removes CPU limit from the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

###removeCpuReservation()

Removes CPU reservation from the resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Success | 1 |
| int | Failure | 0 |

_________________________

