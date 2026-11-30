# [Command] _sovereign sovereign-view operational-status_

Gets the operational status for the Sovereign View resource.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30vb3BlcmF0aW9uYWxzdGF0dXM=/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{}/operationalstatus 2026-10-31-preview -->

#### examples

- Get the operational health of a Sovereign View.
    ```bash
        sovereign sovereign-view operational-status --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --sovereign-view-name myView --mode Summary
    ```
