Representation of a single VMware vSphere Cluster.

#####Inheritance

######Extends:

* [vEasy::Entity](https://github.com/aaremiz/vEasy/wiki/vEasy::Entity)


#####Functions

* [new()](#new)
* [DESTROY()](#destroy)
* [getHosts()](#gethosts)
* [getNetworks()](#getnetworks)
* [getDatastores()](#getdatastores)
* [getVirtualMachines()](#getvirtualmachines)
* [getRootResourcePool()](#getrootresourcepool)
* [getTotalAllocatedMemory()](#gettotalallocatedmemory)
* [getTotalRuntimeMemoryUsage()](#gettotalruntimememoryusage)
* [getEffectiveMemoryCapacity()](#geteffectivememorycapacity)
* [getTotalMemory()](#gettotalmemory)
* [getTotalRuntimeCpuUsage()](#gettotalruntimecpuusage)
* [getEffectiveCpuCapacity()](#geteffectivecpucapacity)
* [getTotalCpuCapacity()](#gettotalcpucapacity)
* [getTotalCpuCoreAmount()](#gettotalcpucoreamount)
* [getTotalCpuThreadAmount()](#gettotalcputhreadamount)
* [getEffectiveHostAmount()](#geteffectivehostamount)
* [getHostAmount()](#gethostamount)
* [isHaEnabled()](#ishaenabled)
* [isDrsEnabled()](#isdrsenabled)
* [configure()](#configure)
* [enableDrs()](#enabledrs)
* [disableDrs()](#disabledrs)
* [setDrsMigrationRate()](#setdrsmigrationrate)
* [setDrsMode()](#setdrsmode)
* [setDrsModeToFullyAutomated()](#setdrsmodetofullyautomated)
* [setDrsModeToPartiallyAutomated()](#setdrsmodetopartiallyautomated)
* [setDrsModeToManual()](#setdrsmodetomanual)
* [enableHa()](#enableha)
* [disableHa()](#disableha)
* [setAdmissionControlFailOverHost()](#setadmissioncontrolfailoverhost)
* [setAdmissionControlFailOverLevel()](#setadmissioncontrolfailoverlevel)
* [setAdmissionControlFailOverResources()](#setadmissioncontrolfailoverresources)
* [addHost()](#addhost)
* [createChildResourcePool()](#createchildresourcepool)
* [createVirtualMachine()](#createvirtualmachine)
* [createVirtualApp()](#createvirtualapp)
* [rescanStorageDevices()](#rescanstoragedevices)
* [rescanVmfsDatastores()](#rescanvmfsdatastores)

_________

###new()

Constructor for [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| class | Automatically set. | Yes |
| vim | [vEasy::Connect](https://github.com/aaremiz/vEasy/wiki/vEasy::Connect) object | Yes |
| arg | ManagedObjectReference or view to a ClusterComputeResource or name of the Cluster Entity. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) | Success: Returns [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) object. | ref |
| int | Failure | 0 |

_________________________

###DESTROY()

Destructor for [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) object.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |

_________________________

###getHosts()

Function that returns HostSystem related to this Cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::HostSystem](https://github.com/aaremiz/vEasy/wiki/vEasy::HostSystem)[] | Array reference to [vEasy::HostSystem](https://github.com/aaremiz/vEasy/wiki/vEasy::HostSystem) objects. | ref |

_________________________

###getNetworks()

Function that returns Networks related to this Cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Network](https://github.com/aaremiz/vEasy/wiki/vEasy::Network)[] | Array reference to [vEasy::Network](https://github.com/aaremiz/vEasy/wiki/vEasy::Network) objects. | ref |

_________________________

###getDatastores()

Function that returns Datastores related to this Cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Datastore](https://github.com/aaremiz/vEasy/wiki/vEasy::Datastore)[] | Array reference to [vEasy::Datastore](https://github.com/aaremiz/vEasy/wiki/vEasy::Datastore) objects. | ref |

_________________________

###getVirtualMachines()

Function that returns VirtualMachines related to this Cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine)[] | Array reference to [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine) objects. | ref |

_________________________

###getRootResourcePool()

Returns clusters root resourcepool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) | [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) object. | ref |

_________________________

###getTotalAllocatedMemory()

Returns total memory amount allocated to VMs in the cluster (MB).

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Memory amount in Megabytes. |  |

_________________________

###getTotalRuntimeMemoryUsage()

Returns how much memory is used at the moment.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Memory amount in Megabytes. |  |

_________________________

###getEffectiveMemoryCapacity()

How much effective memory is available in the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Memory amount in Megabytes. |  |

_________________________

###getTotalMemory()

Returns total memory amount in the cluster in Megabytes

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megabytes |  |

_________________________

###getTotalRuntimeCpuUsage()

Returns current CPU usage in Megahertz

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |

_________________________

###getEffectiveCpuCapacity()

Returns how much effective CPU capacity is available in the cluster in Megahertz.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |

_________________________

###getTotalCpuCapacity()

Returns how much total CPU capacity is available in the cluster in Megahertz.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Megahertz |  |

_________________________

###getTotalCpuCoreAmount()

Returns the total CPU core amount in the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Core amount |  |

_________________________

###getTotalCpuThreadAmount()

Returns the total CPU thread amount in the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Thread amount |  |

_________________________

###getEffectiveHostAmount()

Returns effective host amount in the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Host amount |  |

_________________________

###getHostAmount()

Returns total host amount in the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | Host amount |  |

_________________________

###isHaEnabled()

Checks if High Availability is enabled in the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | HA enabled | 1 |
| int | HA disabled | 0 |
| int | Info not available | 0 |

_________________________

###isDrsEnabled()

Checks if Dynamic Resource Scheduler is enabled in the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int | DRS enabled | 1 |
| int | DRS disabled | 0 |
| int | Info not available | 0 |

_________________________

###configure()



######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| spec |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | 0 |
|  |  | [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task)->new($self, $task) |
|  |  | 0 |

_________________________

###enableDrs()

Enable Dynamic Resource Scheduler

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###disableDrs()

Disable Dynamic Resource Scheduler

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###setDrsMigrationRate()

Set level how aggressively VMs are migrated. 1 = Aggressive, 5 = Conservative

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| level | int 1-5 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###setDrsMode()



######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| mode |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
|  |  | self->configure($config_spec) |

_________________________

###setDrsModeToFullyAutomated()

Set DRS to fully automated mode.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###setDrsModeToPartiallyAutomated()

Set DRS to partially automated mode.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###setDrsModeToManual()

Set DRS to manual mode

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###enableHa()

Enable High Availability.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| int | Enable Admission Control? true/false. Default is enabled. | No |
| int | Enable Host Monitoring? true/false. Default is enabled. | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###disableHa()

Disable High Availability.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###setAdmissionControlFailOverHost()



######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| ref | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| host |  | No |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
|  |  | 0 |

_________________________

###setAdmissionControlFailOverLevel()

Set the level how many host failures the cluster should tolerate.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| int | Host amount | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###setAdmissionControlFailOverResources()

Set CPU and Memory percentages how much of clusters resources should be reserved for HA.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| int | Value between 0-100 | Yes |
| int | Value between 0-100 | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###addHost()

Add HostSystem to cluster. Requires that openssl is installed in the system.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| sting | FQDN/IP of the HostSystem | Yes |
| string | Username | Yes |
| sting | Password | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) | Success: [vEasy::Task](https://github.com/aaremiz/vEasy/wiki/vEasy::Task) object. | ref |
| int | Failure | 0 |

_________________________

###createChildResourcePool()

Creates a new child resourcepool to the cluster.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| string | Name of the new resourcepool | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) | Success: [vEasy::ResourcePool](https://github.com/aaremiz/vEasy/wiki/vEasy::ResourcePool) object. | ref |
| int | Failure | 0 |

_________________________

###createVirtualMachine()

Creates a new VirtualMachine under the root resource pool.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |
| string | Name of the VM | Yes |
| [vEasy::Folder](https://github.com/aaremiz/vEasy/wiki/vEasy::Folder) | Folder where the VM should be placed. | Yes |
| [vEasy::Datastore](https://github.com/aaremiz/vEasy/wiki/vEasy::Datastore) | Datastore where the VM should be placed. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine) | Success: [vEasy::VirtualMachine](https://github.com/aaremiz/vEasy/wiki/vEasy::VirtualMachine) object. | ref |
| int | Failure | 0 |

_________________________

###createVirtualApp()

Creates a new VirtualApp under the root resource pool.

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

###rescanStorageDevices()

Rescan the Cluster's hosts for new storage devices.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int |  | 1 |

_________________________

###rescanVmfsDatastores()

Rescan the Cluster's hosts for new VMFS Datastores.

######Paremeters

| Type | Description | Mandatory |
| :--- | :--- | :--- |
| self | Reference to the [vEasy::Cluster](https://github.com/aaremiz/vEasy/wiki/vEasy::Cluster) to make the function call. | Yes |

######Return Values

| Type | Description | Value |
| :--- | :--- | :--- |
| int |  | 1 |

_________________________

