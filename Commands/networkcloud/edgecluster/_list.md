# [Command] _networkcloud edgecluster list_

List of edge clusters in the provided subscription.

## Versions

### [2023-12-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJz/2023-12-01-preview.xml) **Experimental**

<!-- mgmt-plane /subscriptions/{}/providers/microsoft.networkcloud/edgeclusters 2023-12-01-preview -->
<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters 2023-12-01-preview -->

#### examples

- List of edge clusters in the subscription
    ```bash
        networkcloud edgecluster list
    ```

- List of edge clusters in the resource group
    ```bash
        networkcloud edgecluster list --resource-group "resourceGroupName"
    ```

### [2024-03-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJz/2024-03-01-preview.xml) **Experimental**

<!-- mgmt-plane /subscriptions/{}/providers/microsoft.networkcloud/edgeclusters 2024-03-01-preview -->
<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters 2024-03-01-preview -->

#### examples

- List of edge clusters in the subscription
    ```bash
        networkcloud edgecluster list
    ```

- List of edge clusters in the resource group
    ```bash
        networkcloud edgecluster list --resource-group "resourceGroupName"
    ```

### [2024-05-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJz/2024-05-01-preview.xml) **Experimental**

<!-- mgmt-plane /subscriptions/{}/providers/microsoft.networkcloud/edgeclusters 2024-05-01-preview -->
<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters 2024-05-01-preview -->

#### examples

- List of edge clusters in the subscription
    ```bash
        networkcloud edgecluster list
    ```

- List of edge clusters in the resource group
    ```bash
        networkcloud edgecluster list --resource-group "resourceGroupName"
    ```

### [2026-09-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJz/2026-09-01-preview.xml) **Experimental**

<!-- mgmt-plane /subscriptions/{}/providers/microsoft.networkcloud/edgeclusters 2026-09-01-preview -->
<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters 2026-09-01-preview -->

#### examples

- List of edge clusters in the subscription
    ```bash
        networkcloud edgecluster list
    ```

- List of edge clusters in the resource group
    ```bash
        networkcloud edgecluster list --resource-group "resourceGroupName"
    ```

### [2027-02-01-preview](/Resources/mgmt-plane/L3N1YnNjcmlwdGlvbnMve30vcHJvdmlkZXJzL21pY3Jvc29mdC5uZXR3b3JrY2xvdWQvZWRnZWNsdXN0ZXJz/2027-02-01-preview.xml) **Experimental**

<!-- mgmt-plane /subscriptions/{}/providers/microsoft.networkcloud/edgeclusters 2027-02-01-preview -->
<!-- mgmt-plane /subscriptions/{}/resourcegroups/{}/providers/microsoft.networkcloud/edgeclusters 2027-02-01-preview -->

#### examples

- List of edge clusters in the subscription
    ```bash
        networkcloud edgecluster list
    ```

- List of edge clusters in the resource group
    ```bash
        networkcloud edgecluster list --resource-group "resourceGroupName"
    ```

- List the next page of edge clusters in a subscription
    ```bash
        networkcloud edgecluster list --subscription "00000000-0000-0000-0000-000000000000" --top "10" --skip-token "$CONTINUATION_TOKEN"
    ```

- Limit the number of edge clusters returned by the CLI
    ```bash
        networkcloud edgecluster list --max-items "10"
    ```

- Resume listing edge clusters using the CLI continuation token from a previous page
    ```bash
        networkcloud edgecluster list --max-items "10" --next-token "$NEXT_TOKEN"
    ```
