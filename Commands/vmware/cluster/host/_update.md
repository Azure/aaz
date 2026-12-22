# [Command] _vmware cluster host update_

Update licenses on a host in a cluster.

## Versions

### [2026-03-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5hdnMvcHJpdmF0ZWNsb3Vkcy97fS9jbHVzdGVycy97fS9ob3N0cy97fQ==/2026-03-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.avs/privateclouds/{}/clusters/{}/hosts/{} 2026-03-01 -->

#### examples

- Assign the Windows Server Azure Hybrid Benefit license to a host.
    ```bash
        vmware cluster host update --resource-group group1 --private-cloud-name cloud1 --cluster-name cluster1 --host-id host1 --licenses "[{windows-server:{}}]"
    ```

- Clear the licenses assigned to a host.
    ```bash
        vmware cluster host update --resource-group group1 --private-cloud-name cloud1 --cluster-name cluster1 --host-id host1 --licenses "[]"
    ```
