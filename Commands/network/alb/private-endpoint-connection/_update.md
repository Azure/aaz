# [Command] _network alb private-endpoint-connection update_

Update a PrivateEndpointConnection

## Versions

### [2026-03-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5zZXJ2aWNlbmV0d29ya2luZy90cmFmZmljY29udHJvbGxlcnMve30vcHJpdmF0ZWVuZHBvaW50Y29ubmVjdGlvbnMve30=/2026-03-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.servicenetworking/trafficcontrollers/{}/privateendpointconnections/{} 2026-03-01 -->

#### examples

- Approve a private endpoint connection to an Application Gateway for Containers resource
    ```bash
        network alb private-endpoint-connection update -g test-rg --alb-name test-tc -n test-pec --connection-state "{status:Approved,description:'Approved by admin'}"
    ```
