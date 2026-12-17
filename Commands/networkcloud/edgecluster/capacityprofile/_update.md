# [Command] _networkcloud edgecluster capacityprofile update_

Update the properties or tags associated with the provided capacity profile.

## Versions

### [2026-09-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJzL3t9L2NhcGFjaXR5cHJvZmlsZXMve30=/2026-09-01-preview.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters/{}/capacityprofiles/{} 2026-09-01-preview -->

### [2027-02-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJzL3t9L2NhcGFjaXR5cHJvZmlsZXMve30=/2027-02-01-preview.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters/{}/capacityprofiles/{} 2027-02-01-preview -->

#### examples

- Update capacity profiles for an edge cluster
    ```bash
        networkcloud edgecluster capacityprofile update --edge-cluster-name "edgeClusterName" --resource-group "resourceGroupName" --name "capacityProfileName" --scope "WorkloadClusterAggregate" --scope-references "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/resourceGroupName/providers/Microsoft.NetworkCloud/edgeClusters/edgeClusterName" --tags environment="development"
    ```
