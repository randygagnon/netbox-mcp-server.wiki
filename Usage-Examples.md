# Usage Examples

This guide provides practical examples of using the NetBox MCP Server with various LLM clients.

## Common Queries

### Infrastructure Discovery

1. **List all sites**
   ```text
   What sites do we have in NetBox?
   ```

2. **Find devices in a specific site**
   ```text
   Show me all devices in the London datacenter
   ```

3. **Get rack information**
   ```text
   List all racks in DC1 that are less than 80% utilized
   ```

### IP Management

1. **IP Address Usage**
   ```text
   Show me all IP addresses in the 10.0.0.0/8 network
   ```

2. **VLAN Information**
   ```text
   What VLANs are configured in the production environment?
   ```

3. **Prefix Utilization**
   ```text
   Show me utilization of all IPv4 prefixes
   ```

### Device Management

1. **Device Search**
   ```text
   Find all Cisco switches in the network
   ```

2. **Interface Status**
   ```text
   Show me all interfaces on device core-switch-01
   ```

3. **Hardware Inventory**
   ```text
   List all devices with serial numbers and purchase dates
   ```

### Circuit Management

1. **Provider Information**
   ```text
   Show me all circuits from provider AT&T
   ```

2. **Circuit Capacity**
   ```text
   List circuits with utilization over 80%
   ```

### Virtualization

1. **VM Inventory**
   ```text
   Show all virtual machines running on cluster prod-cluster-01
   ```

2. **Resource Usage**
   ```text
   List VMs with more than 8 CPUs and 16GB RAM
   ```

## Advanced Usage

### Complex Filtering

1. **Multi-criteria Search**
   ```text
   Find all devices that are:
   - Manufactured by Cisco
   - Located in the NYC datacenter
   - Have 10G interfaces
   ```

2. **Status-based Queries**
   ```text
   Show me all devices that are:
   - Currently active
   - Have maintenance due in the next 30 days
   - Are running IOS version 15.x
   ```

### Reporting Queries

1. **Capacity Planning**
   ```text
   Generate a report showing:
   - Rack space utilization per site
   - Power consumption trends
   - Network interface utilization
   ```

2. **Asset Management**
   ```text
   List all devices with:
   - Purchase date
   - Warranty status
   - Support contract details
   ```

### Network Analysis

1. **Connectivity Mapping**
   ```text
   Show me the network path between:
   - Source: web-server-01
   - Destination: db-server-02
   ```

2. **Security Zones**
   ```text
   List all devices in the DMZ with their:
   - IP addresses
   - Connected interfaces
   - Security group assignments
   ```

## Best Practices

1. **Be Specific**
   - Include relevant details in your queries
   - Use exact names when known
   - Specify filters clearly

2. **Use Natural Language**
   - Queries can be written in plain English
   - No need for special syntax
   - The LLM will interpret your intent

3. **Iterative Refinement**
   - Start with broad queries
   - Refine based on results
   - Ask follow-up questions

## Troubleshooting Queries

1. **Validation**
   ```text
   Verify the configuration of device core-switch-01
   ```

2. **Connectivity**
   ```text
   Show me all connections to server web-01
   ```

3. **Audit**
   ```text
   List all changes made to the network in the past week
   ```

For more detailed API information, see the [API Reference](API-Reference) page. 