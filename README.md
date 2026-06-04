# Task 4 – Setup and Use a Firewall on Linux

## Objective

Configure and test basic firewall rules using UFW (Uncomplicated Firewall) on Ubuntu Linux.

## Tools Used

* Ubuntu Linux
* UFW (Uncomplicated Firewall)

## Steps Performed

1. Checked firewall status.
2. Enabled UFW firewall.
3. Added a rule to allow SSH traffic on port 22.
4. Added a rule to block Telnet traffic on port 23.
5. Verified firewall rules.
6. Removed the test rule to restore the original state.

## Commands Used

```bash
sudo ufw status
sudo ufw enable
sudo ufw allow 22/tcp
sudo ufw deny 23/tcp
sudo ufw status numbered
sudo ufw delete <rule_number>
```

## Results

* SSH traffic on port 22 was allowed.
* Telnet traffic on port 23 was blocked.
* Firewall rules were successfully verified.
* Test rule was removed after verification.

## Key Concepts

* Firewall Configuration
* Inbound Rules
* Network Traffic Filtering
* UFW Management
* Port Security

## Conclusion

Successfully configured and tested firewall rules using UFW. The task demonstrated how firewalls control network access and improve system security by allowing or blocking traffic on specific ports.
