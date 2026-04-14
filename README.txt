# Firewall Configuration using UFW

## Objective
The objective of this task is to configure and test firewall rules to control network traffic by allowing and blocking specific ports, and to understand how firewalls filter traffic.

---

## Tool Used
- UFW (Uncomplicated Firewall) on Linux

---

## Target System
Local Machine (Kali Linux)

---

## Steps Performed

### 1. Installed UFW
Updated package list and installed UFW firewall.

### 2. Enabled Firewall
Activated UFW to start filtering traffic.

### 3. Checked Existing Rules
Verified current firewall status and default policies using:
- `sudo ufw status`
- `sudo ufw status verbose`
- `sudo ufw status numbered`

### 4. Blocked Telnet Port (23)
Added a rule to deny incoming traffic on port 23:
- `sudo ufw deny 23`

### 5. Verified Rule
Confirmed that port 23 was blocked using:
- `sudo ufw status numbered`

### 6. Tested Blocked Port
Attempted connection using:
- `telnet localhost 23`

Result:
- Connection failed (connection refused), indicating restricted access.

### 7. Allowed SSH Port (22)
Added rule to allow SSH access:
- `sudo ufw allow 22`

### 8. Tested SSH Connection
Started SSH service and verified connection:
- `sudo systemctl start ssh`
- `ssh localhost`

### 9. Removed Test Rule
Deleted the Telnet block rule to restore system state:
- `sudo ufw delete deny 23`

---

## Observations
- Firewall successfully blocked traffic on port 23.
- SSH access on port 22 was allowed and functional.
- Default firewall policy blocked incoming traffic and allowed outgoing traffic.
- Connection failure on port 23 may also occur if no service is running, so firewall testing should ideally be done with an active service.

---

## How Firewall Filters Traffic
A firewall filters traffic by inspecting network packets and applying rules based on parameters such as IP address, port number, and protocol.

- Incoming traffic is checked against rules.
- Matching rules determine whether traffic is allowed or denied.
- If no rule matches, default policy is applied.
- Stateful firewalls track active connections and allow related traffic automatically.

---

## Conclusion
The firewall was successfully configured to block and allow specific ports. This demonstrates how firewall rules help control network access and improve system security by reducing exposure to unnecessary services.

