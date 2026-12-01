# [Command] _horizondb cluster pool node list_

List the service-managed nodes allocated to a HorizonDB pool.

## Versions

### [2026-10-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5ob3Jpem9uZGIvY2x1c3RlcnMve30vcG9vbHMve30vbm9kZXM=/2026-10-01-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.horizondb/clusters/{}/pools/{}/nodes 2026-10-01-preview -->

#### examples

- List the service-managed nodes allocated to a HorizonDB pool.
    ```bash
        horizondb cluster pool node list --resource-group example-resource-group --cluster-name example-cluster --pool-name example-pool
    ```
