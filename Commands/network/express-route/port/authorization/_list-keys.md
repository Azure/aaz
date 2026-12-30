# [Command] _network express-route port authorization list-keys_

Get the authorization key of an ExpressRoute port authorization.

## Versions

### [2026-01-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrL2V4cHJlc3Nyb3V0ZXBvcnRzL3t9L2F1dGhvcml6YXRpb25zL3t9L2xpc3RrZXlz/2026-01-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.network/expressrouteports/{}/authorizations/{}/listkeys 2026-01-01 -->

#### examples

- Get the authorization key of an ExpressRoute port authorization.
    ```bash
        network express-route port authorization list-keys -g MyResourceGroup --port-name MyPort -n MyAuthorization
    ```
