# API Reference

The NetBox MCP Server provides three main tools for interacting with NetBox data:

## Tools

### 1. get_objects

Retrieves objects from NetBox based on their type and filters.

```python
def get_objects(object_type: str, filters: dict)
```

#### Parameters
- `object_type`: String representing the NetBox object type
- `filters`: Dictionary of filters to apply to the API call

#### Supported Object Types

##### DCIM (Device and Infrastructure)
- `cables`
- `console-ports`
- `console-server-ports`
- `devices`
- `device-bays`
- `device-roles`
- `device-types`
- `front-ports`
- `interfaces`
- `inventory-items`
- `locations`
- `manufacturers`
- `modules`
- `module-bays`
- `module-types`
- `platforms`
- `power-feeds`
- `power-outlets`
- `power-panels`
- `power-ports`
- `racks`
- `rack-reservations`
- `rack-roles`
- `regions`
- `sites`
- `site-groups`
- `virtual-chassis`

##### IPAM (IP Address Management)
- `asns`
- `asn-ranges`
- `aggregates`
- `fhrp-groups`
- `ip-addresses`
- `ip-ranges`
- `prefixes`
- `rirs`
- `roles`
- `route-targets`
- `services`
- `vlans`
- `vlan-groups`
- `vrfs`

##### Circuits
- `circuits`
- `circuit-types`
- `circuit-terminations`
- `providers`
- `provider-networks`

##### Virtualization
- `clusters`
- `cluster-groups`
- `cluster-types`
- `virtual-machines`
- `vm-interfaces`

##### Tenancy
- `tenants`
- `tenant-groups`
- `contacts`
- `contact-groups`
- `contact-roles`

##### VPN
- `ike-policies`
- `ike-proposals`
- `ipsec-policies`
- `ipsec-profiles`
- `ipsec-proposals`
- `l2vpns`
- `tunnels`
- `tunnel-groups`

##### Wireless
- `wireless-lans`
- `wireless-lan-groups`
- `wireless-links`

### 2. search_netbox

Performs a global search across NetBox objects.

```python
def search_netbox(query: str, limit: int = 10)
```

#### Parameters
- `query`: Search string to look for across NetBox objects
- `limit`: Maximum number of results to return (default: 10)

#### Returns
List of matching objects across different NetBox models

### 3. get_object_by_id

Gets detailed information about a specific NetBox object by its ID.

```python
def get_object_by_id(object_type: str, object_id: int)
```

#### Parameters
- `object_type`: String representing the NetBox object type
- `object_id`: The numeric ID of the object

#### Returns
Complete object details

## Example Usage

### Get all devices in a site
```python
devices = get_objects("devices", {"site": "DC1"})
```

### Search for a specific device
```python
results = search_netbox("core-switch-01")
```

### Get details of a specific IP address
```python
ip = get_object_by_id("ip-addresses", 123)
```

## Error Handling

The API will raise exceptions in the following cases:

1. Invalid object type
2. Authentication failure
3. Network connectivity issues
4. Invalid filters
5. Object not found

For detailed error handling, refer to the [Troubleshooting](Troubleshooting) guide. 