# [Command] _network express-route auth list-keys_

Get the authorization key of an ExpressRoute circuit authorization.

## Versions

### [2026-01-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrL2V4cHJlc3Nyb3V0ZWNpcmN1aXRzL3t9L2F1dGhvcml6YXRpb25zL3t9L2xpc3RrZXlz/2026-01-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.network/expressroutecircuits/{}/authorizations/{}/listkeys 2026-01-01 -->

#### examples

- Get the authorization key of an ExpressRoute circuit authorization.
    ```bash
        network express-route auth list-keys -g MyResourceGroup --circuit-name MyCircuit -n MyAuthorization
    ```
