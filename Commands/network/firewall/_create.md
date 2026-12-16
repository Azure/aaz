# [Command] _network firewall create_

Create an Azure Firewall.

## Versions

### [2022-01-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrL2F6dXJlZmlyZXdhbGxzL3t9/2022-01-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.network/azurefirewalls/{} 2022-01-01 -->

#### examples

- Create a Azure firewall with private ranges
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --private-ranges 10.0.0.0 10.0.0.0/16 IANAPrivateRanges
    ```

- Create a Virtual WAN Secure Hub Firewall
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Standard --virtual-hub MyVirtualHub1 --public-ip-count 1
    ```

- Create a Basic SKU Firewall with Management IP Configuration
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_VNet --tier Basic --vnet-name MyVNet --conf-name MyIpConfig --m-conf-name MyManagementIpConfig --m-public-ip MyPublicIp
    ```

- Create a Basic SKU Firewall with Virtual Hub
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Basic --vhub MyVHub --public-ip-count 2
    ```

### [2024-10-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrL2F6dXJlZmlyZXdhbGxzL3t9/2024-10-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.network/azurefirewalls/{} 2024-10-01 -->

#### examples

- Create a Azure firewall with private ranges
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --private-ranges 10.0.0.0 10.0.0.0/16 IANAPrivateRanges
    ```

- Create a Virtual WAN Secure Hub Firewall
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Standard --virtual-hub MyVirtualHub1 --public-ip-count 1
    ```

- Create a Basic SKU Firewall with Management IP Configuration
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_VNet --tier Basic --vnet-name MyVNet --conf-name MyIpConfig --m-conf-name MyManagementIpConfig --m-public-ip MyPublicIp
    ```

- Create a Basic SKU Firewall with Virtual Hub
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Basic --vhub MyVHub --public-ip-count 2
    ```

- Create Azure Firewall With AutoscaleConfiguration
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --min-capacity 4
        network firewall create -g MyResourceGroup -n MyFirewall --min-capacity 10 --max-capacity 10
    ```

### [2025-09-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrL2F6dXJlZmlyZXdhbGxzL3t9/2025-09-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.network/azurefirewalls/{} 2025-09-01 -->

#### examples

- Create a Azure firewall with private ranges
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --private-ranges 10.0.0.0 10.0.0.0/16 IANAPrivateRanges
    ```

- Create a Virtual WAN Secure Hub Firewall
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Standard --virtual-hub MyVirtualHub1 --public-ip-count 1
    ```

- Create a Basic SKU Firewall with Management IP Configuration
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_VNet --tier Basic --vnet-name MyVNet --conf-name MyIpConfig --m-conf-name MyManagementIpConfig --m-public-ip MyPublicIp
    ```

- Create a Basic SKU Firewall with Virtual Hub
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Basic --vhub MyVHub --public-ip-count 2
    ```

- Create Azure Firewall With AutoscaleConfiguration
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --min-capacity 4
        network firewall create -g MyResourceGroup -n MyFirewall --min-capacity 10 --max-capacity 10
    ```

### [2026-05-01](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcmVzb3VyY2Vncm91cHMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrL2F6dXJlZmlyZXdhbGxzL3t9/2026-05-01.xml) **Stable**

<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.network/azurefirewalls/{} 2026-05-01 -->

#### examples

- Create a Azure firewall with private ranges
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --private-ranges 10.0.0.0 10.0.0.0/16 IANAPrivateRanges
    ```

- Create a Virtual WAN Secure Hub Firewall
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Standard --virtual-hub MyVirtualHub1 --public-ip-count 1
    ```

- Create a Basic SKU Firewall with Management IP Configuration
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_VNet --tier Basic --vnet-name MyVNet --conf-name MyIpConfig --m-conf-name MyManagementIpConfig --m-public-ip MyPublicIp
    ```

- Create a Basic SKU Firewall with Virtual Hub
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --sku AZFW_Hub --tier Basic --vhub MyVHub --public-ip-count 2
    ```

- Create Azure Firewall With AutoscaleConfiguration
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --min-capacity 4
        network firewall create -g MyResourceGroup -n MyFirewall --min-capacity 10 --max-capacity 10
    ```

- Create Azure Firewall With TCP Idle Timeout
    ```bash
        network firewall create -g MyResourceGroup -n MyFirewall --tcp-idle-timeout 15
    ```
