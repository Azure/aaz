# [Command] _sovereign sovereign-view update_

Update the Sovereign View resource.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30=/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{} 2026-10-31-preview -->

#### examples

- Update tags on an existing Sovereign View.
    ```bash
        sovereign sovereign-view update --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --name myView --tags "@tags.json"
    ```
