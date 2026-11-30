# [Command] _sovereign sovereign-view compliance-detail_

Gets compliance details for the Sovereign View resource.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30vY29tcGxpYW5jZWRldGFpbHM=/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{}/compliancedetails 2026-10-31-preview -->

#### examples

- Get a page of evaluated resources for a Sovereign View.
    ```bash
        sovereign sovereign-view compliance-detail --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --sovereign-view-name myView --top 10 --skip 0
    ```
