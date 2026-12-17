# [Command] _networkcloud edgecluster scan-runtime_

Triggers the execution of a runtime protection scan to detect and remediate detected issues, in accordance with the edge cluster configuration.

## Versions

### [2027-02-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJzL3t9L3NjYW5ydW50aW1l/2027-02-01-preview.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters/{}/scanruntime 2027-02-01-preview -->

#### examples

- Scan the runtime of an edge cluster
    ```bash
        networkcloud edgecluster scan-runtime --name "edgeClusterName" --resource-group "resourceGroupName" --scan-activity "Scan"
    ```
