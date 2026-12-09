# [Command] _horizondb cluster authentication microsoft-entra update_

Update the service-created Microsoft Entra authentication method.

## Versions

### [2026-10-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5ob3Jpem9uZGIvY2x1c3RlcnMve30vYXV0aGVudGljYXRpb25zL21pY3Jvc29mdGVudHJh/2026-10-01-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.horizondb/clusters/{}/authentications/microsoftentra 2026-10-01-preview -->

#### examples

- Disable Microsoft Entra authentication without modifying existing database roles
    ```bash
        horizondb cluster authentication microsoft-entra update --resource-group example-resource-group --cluster-name example-cluster --state Disabled
    ```
