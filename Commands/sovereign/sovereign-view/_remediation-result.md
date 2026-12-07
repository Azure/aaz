# [Command] _sovereign sovereign-view remediation-result_

Fetches the result of a previously triggered remediation.

## Versions

### [2026-10-31-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zb3ZlcmVpZ24vc292ZXJlaWdudmlld3Mve30vcmVtZWRpYXRpb25yZXN1bHQ=/2026-10-31-preview.xml) **Preview**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.sovereign/sovereignviews/{}/remediationresult 2026-10-31-preview -->

#### examples

- Get the result using an identifier actually returned by remediate.
    ```bash
        sovereign sovereign-view remediation-result --subscription 00000000-0000-0000-0000-000000000000 --resource-group myResourceGroup --sovereign-view-name myView --remediation-id 11111111-1111-4111-8111-111111111111
    ```
