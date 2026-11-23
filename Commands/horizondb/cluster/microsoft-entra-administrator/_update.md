# [Command] _horizondb cluster microsoft-entra-administrator update_

Update a PostgreSQL role that is a member of azure_pg_admin and mapped to a Microsoft Entra principal.

## Versions

### [2026-10-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5ob3Jpem9uZGIvY2x1c3RlcnMve30vbWljcm9zb2Z0ZW50cmFhZG1pbmlzdHJhdG9ycy97fQ==/2026-10-01-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.horizondb/clusters/{}/microsoftentraadministrators/{} 2026-10-01-preview -->

#### examples

- Create or replace a Microsoft Entra administrator for a HorizonDB cluster
    ```bash
        horizondb cluster microsoft-entra-administrator update --resource-group example-resource-group --cluster-name example-cluster --object-id 11111111-1111-1111-1111-111111111111 --principal-name database.administrators@contoso.com --principal-type Group --tenant-id 22222222-2222-2222-2222-222222222222
    ```
