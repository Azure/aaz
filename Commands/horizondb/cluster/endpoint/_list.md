# [Command] _horizondb cluster endpoint list_

List the service-generated Endpoints in a cluster. The collection contains the Cluster-scoped Endpoint named cluster and one Pool-scoped Endpoint for each pool.

## Versions

### [2026-10-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5ob3Jpem9uZGIvY2x1c3RlcnMve30vZW5kcG9pbnRz/2026-10-01-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.horizondb/clusters/{}/endpoints 2026-10-01-preview -->

#### examples

- List HorizonDB endpoints in a cluster
    ```bash
        horizondb cluster endpoint list --resource-group example-resource-group --cluster-name example-cluster
    ```
