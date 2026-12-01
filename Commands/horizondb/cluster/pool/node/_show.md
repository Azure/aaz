# [Command] _horizondb cluster pool node show_

Show the role and availability zone of a service-managed HorizonDB node.

## Versions

### [2026-10-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5ob3Jpem9uZGIvY2x1c3RlcnMve30vcG9vbHMve30vbm9kZXMve30=/2026-10-01-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.horizondb/clusters/{}/pools/{}/nodes/{} 2026-10-01-preview -->

#### examples

- Show the role and availability zone of a service-managed HorizonDB node.
    ```bash
        horizondb cluster pool node show --resource-group example-resource-group --cluster-name example-cluster --pool-name example-pool --name node-01
    ```
