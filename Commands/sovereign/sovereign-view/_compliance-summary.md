# [Command] _sovereign sovereign-view compliance-summary_

Gets the compliance summary for the Sovereign View resource.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30vY29tcGxpYW5jZXN1bW1hcnk=/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{}/compliancesummary 2026-10-31-preview -->

#### examples

- Get the latest compliance summary for a Sovereign View.
    ```bash
        sovereign sovereign-view compliance-summary --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --sovereign-view-name myView
    ```
