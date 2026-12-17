# [Command] _sovereign sovereign-view compliance-resource-detail_

Gets the compliance reasoning for given resource and dimension, including the reasoning for its linked and replica resources.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30vY29tcGxpYW5jZXJlc291cmNlZGV0YWlscw==/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{}/complianceresourcedetails 2026-10-31-preview -->

#### examples

- Get DataResidency reasoning for an evaluated resource.
    ```bash
        sovereign sovereign-view compliance-resource-detail --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --sovereign-view-name myView --dimension DataResidency --resource-id /subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/myResourceGroup/providers/Microsoft.Compute/virtualMachines/myVM
    ```
