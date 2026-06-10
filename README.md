# Small Business Network Security Hardening and PCI DSS Gap Assessment

A hands-on security project securing a real, single location independent restaurant that accepts card payments through a Clover (Fiserv) point of sale system. The business name, location, network names, and credentials are intentionally omitted from this public writeup.

## Summary

The business ran on a single flat network where the payment terminals shared connectivity with guest and staff personal devices. I assessed the environment, segmented the network, hardened the wireless configuration, verified the result, and produced a PCI DSS gap assessment with a remediation roadmap.

## Environment

- ISP fiber gateway (consumer and small business all in one unit)
- Clover (Fiserv) payment terminals, one wired and the rest wireless
- Initial state: a single /24 subnet shared by the POS, a back office PC, and 100+ cumulative client devices

## Objectives

1. Reduce the exposure of the cardholder data environment
2. Separate guest and staff personal devices from the payment terminals
3. Harden the wireless configuration
4. Assess the business against PCI DSS and document remediation

## Methodology

1. **Asset discovery.** Identified the gateway, inventoried connected devices, and ran an `nmap -sn` sweep to baseline the flat network.
2. **Segmentation.** Enabled an isolated guest SSID set to internet only access on its own subnet, separating guest and personal traffic from the POS.
3. **Wireless hardening.** Disabled WPS on both bands, upgraded encryption from WPA2 only to WPA2 and WPA3, and replaced the default SSID and passphrase with strong custom values.
4. **Verification.** Connected a device to the guest network and ran a client side scan, confirming the payment terminals and back office systems were not reachable from the guest segment.
5. **PCI DSS gap assessment.** Assessed the environment against the applicable SAQ, documented compliant controls and gaps, and built a remediation roadmap, an incident response sheet, and a card handling policy.

## Before and After

![Before and after network segmentation](network_segmentation_diagram.PNG)

- **Before:** one flat subnet with POS, back office, and all guest and personal devices together.
- **After:** POS and business devices on the main SSID, guests isolated on a separate subnet with internet only access.

## Outcomes

- Guest devices isolated from the payment terminals, verified by scan
- Wireless attack surface reduced: WPS off, WPA3 enabled, no default credentials
- PCI gaps reduced from 6 to 3 open plus 2 partial items, with the hardest controls already in place
- Written incident response plan and card handling policy delivered to the business

## Scope and honesty notes

- Card processing itself is handled by the PCI compliant processor. This project secured the surrounding environment: the network, the devices, and the policies.
- The guest isolation is SSID level client isolation on a separate subnet, not VLAN based segmentation. A dedicated layer 3 firewall would be the next step for true VLANs.

## Skills demonstrated

Network segmentation, wireless hardening, asset discovery, control verification, PCI DSS and GRC documentation, risk communication.

## Resume bullets

- Conducted a security assessment of a small business network supporting card payment terminals, identifying that point of sale systems shared an unsegmented flat subnet with guest and staff personal devices.
- Implemented network segmentation by enabling an isolated guest SSID with internet only access on a separate subnet, then validated isolation with a client side network scan confirming the POS was unreachable from the guest segment.
- Hardened wireless security by disabling WPS, upgrading encryption to WPA2 and WPA3, and replacing the default SSID and passphrase with strong custom values.
- Performed a PCI DSS gap assessment against the applicable SAQ, reducing open gaps from 6 to 3 plus 2 partial items, and authored an incident response plan and a card handling policy.
