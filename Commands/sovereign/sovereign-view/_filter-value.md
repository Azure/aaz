# [Command] _sovereign sovereign-view filter-value_

Gets filter values for the Sovereign View resource.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30vZmlsdGVydmFsdWVz/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{}/filtervalues 2026-10-31-preview -->

#### examples

- Get the region filter values from an evaluated Sovereign View.
    ```bash
        sovereign sovereign-view filter-value --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --sovereign-view-name myView --requested-filter Region
    ```
