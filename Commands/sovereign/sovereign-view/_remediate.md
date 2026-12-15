# [Command] _sovereign sovereign-view remediate_

Generate a Data Residency remediation bundle for the specified Azure resources.

After the operation completes, use the returned remediation ID with `remediation-result` to fetch the bundle. This action does not deploy the bundle or move resources.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30vcmVtZWRpYXRl/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{}/remediate 2026-10-31-preview -->

#### examples

- Remediate only explicitly approved disposable resources using a reviewed request file.
    ```bash
        sovereign sovereign-view remediate --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --sovereign-view-name myView --dimension-type DataResidency --residency-request "@residency-request.json"
    ```
