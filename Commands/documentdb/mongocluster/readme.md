# [Group] _documentdb mongocluster_

Manage Azure DocumentDB mongo clusters.

## Subgroups

- [firewall-rule](/Commands/documentdb/mongocluster/firewall-rule/readme.md)
: Manage Firewall Rule

- [identity](/Commands/documentdb/mongocluster/identity/readme.md)
: Manage Identity

- [microsoft-entra-user](/Commands/documentdb/mongocluster/microsoft-entra-user/readme.md)
: Manage Microsoft Entra ID users on a mongo cluster.

- [replica](/Commands/documentdb/mongocluster/replica/readme.md)
: Manage Replica

- [user](/Commands/documentdb/mongocluster/user/readme.md)
: Manage User

## Commands

- [check-name-availability](/Commands/documentdb/mongocluster/_check-name-availability.md)
: Check if mongo cluster name is available for use.

- [create](/Commands/documentdb/mongocluster/_create.md)
: Create a mongo cluster. Update overwrites all properties for the resource. To only modify some of the properties, use PATCH.

- [delete](/Commands/documentdb/mongocluster/_delete.md)
: Delete a mongo cluster.

- [list](/Commands/documentdb/mongocluster/_list.md)
: List all the mongo clusters in a given subscription.

- [list-connection-strings](/Commands/documentdb/mongocluster/_list-connection-strings.md)
: List mongo cluster connection strings. This includes the default connection string using SCRAM-SHA-256, as well as other connection strings supported by the cluster.

- [show](/Commands/documentdb/mongocluster/_show.md)
: Get information about a mongo cluster.

- [update](/Commands/documentdb/mongocluster/_update.md)
: Update a mongo cluster. Only the properties specified in the request are modified; all other properties are left unchanged (HTTP PATCH). Generic update arguments (--set, --add, --remove) are supported.
