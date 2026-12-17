# [Command] _networkcloud edgecluster rotate-credential_

Rotate the specified edge cluster credential.

## Versions

### [2027-02-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJzL3t9L3JvdGF0ZWNyZWRlbnRpYWw=/2027-02-01-preview.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters/{}/rotatecredential 2027-02-01-preview -->

#### examples

- Rotate the managed console credentials of an edge cluster
    ```bash
        networkcloud edgecluster rotate-credential --name "edgeClusterName" --resource-group "resourceGroupName" --credentials "Console"
    ```
