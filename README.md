# MAP Visualization Dashboard (RFC 7597/7599)

This document provides a conceptual, architectural framework of the **MAP (Mapping of Address and Port)** translation mechanics. It explains the relationship between provisioning prefixes, port allocation structures, and IPv4/IPv6 translation mappings without relying on specific default configuration values.

## 🎛 1. Architectural Components & Input Configurations

MAP leverages a stateless mapping rule architecture to translate traffic between IPv4-only hosts and IPv6-only infrastructure. The parameters below define the boundaries of a given MAP domain.

### IPv6 Mapping Rule Components

The IPv6 mapping rule defines how the service provider allocates IPv6 address blocks to accommodate shared IPv4 subscribers.

-   **Rule IPv6 Prefix**: The base IPv6 routing prefix assigned to the MAP domain by the network operator. This prefix acts as the anchor for all customer allocations.
    
-   **EA-bits (Embedded Address) Length (**$EA$**)**: The total number of bits embedded in the delegated IPv6 prefix that represent user-specific parameters. These bits are divided into two distinct logical fields:
    
    1.  **IPv4 Suffix bits**: The trailing bits of the subscriber's assigned IPv4 address that extend beyond the base Rule IPv4 Prefix.
        
    2.  **PSID bits (**$k$**)**: The specific index representing the subscriber's assigned port set.
        
-   **Enduser Prefix Length**: The size of the delegated prefix ($\text{Prefix}_{\text{Enduser}}$) allocated to the subscriber's Customer Premises Equipment (CPE) for routing within their local area network. It is determined by adding the EA-bits length to the base Rule IPv6 Prefix length:
    
    $$\text{Prefix}_{\text{Enduser}} = \text{Prefix}_{\text{Rule\_IPv6}} + EA$$
-   **Interface ID (IID) Length**: A static 64-bit field representing the host portion of the IPv6 address. In MAP, the IID is specifically formatted to carry mapping metadata statelessly.
    

### Rule IPv4 Prefix

The shared public IPv4 address prefix configured on the Border Relay (BR) and CPEs. This prefix represents the aggregate pool of IPv4 addresses shared among subscribers in the MAP domain.

### Port Allocation Parameters

These parameters govern how the 16-bit TCP/UDP port space is partitioned among subscribers sharing a single public IPv4 address.  Note: Many implementations also used these allocations for selected attributes such as the ICMP Identifier and fragment ID to make the subscriber unique.

-   **Sharing Ratio (**$R$**)**: The overcommit ratio representing how many distinct subscribers share a single IPv4 address. To facilitate binary alignment, the sharing ratio must always be a power of 2:
    
    $$R = 2^k$$
-   **PSID bits (**$k$**)**: The length, in bits, of the Port Set Identifier. It represents the binary exponent of the Sharing Ratio ($k = \log_2 R$).
    
-   **PSID Offset (**$a$**)**: The number of offset bits used to shift the allocated port blocks. This offset ensures that well-known system ports (typically $0 - 1023$, which correspond to the first grid slot) are excluded from subscriber allocation.
    
-   **PSID Value**: The specific numerical index assigned to a given subscriber CPE sharing an IPv4 address. It ranges dynamically from $0$ up to $2^k - 1$.
    

## 📊 2. Dynamic Port Anatomy

A TCP/UDP port is a 16-bit field. In a MAP domain, these 16 bits are structured into three distinct logical segments to statelessly assign non-overlapping port sets:

```
+---------------------------------------------------------------------------------------------------+
|                                    Port-Restricted Port Fields                                    |
+----------------------------------------+--------------------------+-------------------------------+
|             PSID Offset (a)            |      PSID Value (k)      |      Contiguous Ports (m)     |
|             "a a a ... a"              |      "k k k ... k"       |         "m m m ... m"         |
|                 a bits                 |          k bits          |             m bits            |
+----------------------------------------+--------------------------+-------------------------------+

```

### Bit-Field Descriptions

-   **PSID Offset (**$a$**)**: The high-order bits of the port number. These bits act as a coarse-grain counter that cycles across the entire 16-bit port spectrum. The value of $a$ determines the number of separated port ranges a user receives.
    
-   **PSID Value (**$k$**)**: The middle-order bits containing the subscriber's unique Port Set Identifier. These bits are statically bound to the subscriber, ensuring that each user has access to a unique port slice in every bracket.
    
-   **Contiguous Ports (**$m$**)**: The low-order bits representing the block size of consecutive ports allocated to the user. This is calculated as the remaining available space:
    
    $$m = 16 - a - k$$

## 📈 3. Port Allocation Statistics

The partition of the 16-bit port field yields the following systemic statistics:

-   **Number of Port Ranges**: The number of distinct port brackets assigned to each subscriber, excluding the well-known port space (where the offset $a = 0$):
    
    $$\text{Number of Ranges} = 2^a - 1 \quad (\text{if } a > 0)$$
-   **Ports per Range**: The size of each contiguous block of ports:
    
    $$\text{Ports per Range} = 2^m$$
-   **Total Ports Allocated per Subscriber**: The aggregate number of usable ports delegated to a single client CPE:
    
    $$\text{Total Ports} = (2^a - 1) \cdot 2^m$$
-   **Total MAP Users Supported per IP**: The maximum number of subscribers sharing a single IPv4 address (equal to the Sharing Ratio):
    
    $$\text{Users per IP} = 2^k$$
-   **Total MAP Users Supported by Rule Prefix**: The total subscriber capacity of a single MAP rule:
    
    $$\text{Total Users} = 2^{EA}$$

## 🔑 4. Assigned Resources & Mapping Outputs

### Assigned Port Range(s)

MAP utilizes a **port-clustering algorithm** defined in RFC 7597. Rather than allocating a single large chunk of contiguous ports to a user, the algorithm spreads a subscriber’s allocation across the entire 16-bit spectrum ($1024 \le \text{Port} \le 65535$). This distribution optimizes port diversity, reduces security exposure, and mitigates the risk of port exhaustion or collision during parallel outgoing connections.

#### Mathematical Model

For any given **PSID Value** ($0 \le \text{PSID} \le 2^k - 1$), the assigned port ranges are derived algorithmically:

1.  **Range Spacing (Step Size)**:
    
    The distance between the start of each allocated port block is determined by the PSID Offset ($a$):
    
    $$\text{Step Size} = 2^{16-a}$$
2.  **Block Size (Ports per Range)**:
    
    The size of each contiguous block of ports is governed by the remaining bits ($m = 16 - a - k$):
    
    $$\text{Block Size} = 2^m$$
3.  **Iterative Range Generation**:
    
    To exclude the system port range ($0 - 1023$), we iterate an index variable $y$ from $1$ up to $2^a - 1$ (if $a > 0$). The boundaries for each range block $y$ are calculated as:
    
    $$\text{Start Port}(y) = (y \cdot \text{Step Size}) + (\text{PSID} \cdot \text{Block Size})$$$$\text{End Port}(y) = \text{Start Port}(y) + \text{Block Size} - 1$$

#### Behavioral Interpretation

-   **The Step Size** acts as a coarse-grain grid across the port spectrum.
    
-   **The PSID Value** acts as a fine-grain selector, picking exactly one small "slice" (of size $2^m$) belonging to the subscriber out of the $2^k$ total slices available in each grid slot.
    
-   As the **PSID Value** increments, the user’s entire set of port ranges shifts forward uniformly within their respective brackets, ensuring zero overlapping allocations between subscribers sharing the same IPv4 address.
    

### Network Addresses

Stateless MAP translation relies on a deterministic mapping between a subscriber's public IPv4 parameters and their delegated IPv6 address.

#### MAP IPv6 Address Assembly

A 128-bit MAP IPv6 address is constructed by concatenating four distinct address components:

1.  **Rule IPv6 Prefix** (high-order bits): The service provider's base routing prefix.
    
2.  **EA-bits** (Embedded Address): Composed of the IPv4 address suffix and the PSID. This statelessly ties the shared IPv4 parameters directly into the IPv6 address.
    
3.  **Subnet ID**: Local prefix space delegated to the customer's internal LAN routers. For the first prefix (WAN edge), this is set to $0$.
    
4.  **Interface Identifier (IID)** (low-order 64 bits): Built strictly according to **RFC 7597 Section 6**:
    
    -   **Constant field** (bits 48-63): Set to `0x0000` to avoid conflicts with other standard address formats.
        
    -   **IPv4 Address field** (bits 16-47): The complete, reconstructed WAN IPv4 address.
        
    -   **PSID field** (bits 0-15): The subscriber's PSID value, left-padded with zeros to fill the 16-bit boundary.
        

#### WAN IPv4 Address Reconstruction

The shared WAN IPv4 address assigned to a subscriber is reconstructed by combining:

-   The operator's base **Rule IPv4 Prefix**.
    
-   The unique **IPv4 address suffix** extracted from the EA-bits.
    

#### Enduser Prefix

The delegated IPv6 prefix assigned to the subscriber CPE. By cycling through the available IPv4 suffix indices within the EA-bits, the operator can assign distinct Enduser Prefixes to individual subscribers sharing the same rule.
