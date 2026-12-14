# Wi-Fi Alliance Certification: Fundamentals and Testing

## 1. Introduction to Wi-Fi Alliance

The Wi-Fi Alliance (WFA) is an industry organization that develops Wi-Fi certification programmes to promote interoperability and consistent implementation of Wi-Fi technologies across products from different manufacturers.

Its certification programmes evaluate products against applicable requirements, which may include interoperability, conformance, and security requirements.

### Why is Wi-Fi certification important?

Enterprise environments commonly contain wireless devices from multiple manufacturers.

For example:
- Zebra handheld scanners.
- Cisco or Aruba access points.
- Wireless printers.
- Laptops and mobile devices.
- Enterprise authentication infrastructure.

These devices must communicate reliably despite differences in hardware, software, drivers, and implementation.

Wi-Fi certification helps establish confidence that products meet the requirements of the applicable certification programme.

**Important:** Certification does not guarantee perfect performance, protection against every possible security threat, or compatibility with every network configuration. It validates the requirements within the applicable certification scope.

---

## 2. IEEE 802.11 vs Wi-Fi Alliance

### IEEE 802.11

IEEE 802.11 defines the technical standards for Wireless Local Area Networks (WLAN).

It specifies wireless communication behaviour at the Physical (PHY) and Medium Access Control (MAC) layers.

Examples:

| IEEE Standard | Wi-Fi Generation |
|---|---|
| 802.11n | Wi-Fi 4 |
| 802.11ac | Wi-Fi 5 |
| 802.11ax | Wi-Fi 6 / Wi-Fi 6E |
| 802.11be | Wi-Fi 7 |

### Wi-Fi Alliance

The Wi-Fi Alliance develops certification programmes and evaluates products against applicable programme requirements to promote interoperability and consistent implementation.

### Key Difference

IEEE defines the underlying technical standards, while WFA develops certification programmes to evaluate product implementations against applicable requirements.

---

## 3. Types of Wi-Fi Testing

### 3.1 Conformance Testing

Conformance testing verifies whether a device follows the applicable technical specifications and certification programme requirements.

Example:

Verifying that a Wi-Fi client correctly implements the required security procedure.

### 3.2 Interoperability Testing

Interoperability testing verifies whether devices from different manufacturers can communicate and work together correctly.

Example:

Testing whether a Zebra handheld successfully connects to an enterprise access point and completes the required security and connectivity procedures.

### 3.3 Product Validation Testing

Product validation checks whether a product meets its functional, performance, reliability, and product-specific requirements.

Example:

Testing a residential gateway for connectivity stability, throughput, roaming, and security behaviour.

### 3.4 Certification Testing

Certification testing evaluates a product against the requirements of a defined certification programme.

It can include applicable conformance, interoperability, security, and other programme-specific testing.

### Comparison

| Testing Type | Main Objective |
|---|---|
| Conformance | Verify compliance with applicable technical requirements |
| Interoperability | Verify communication between different products |
| Product Validation | Verify product-specific requirements |
| Certification | Verify eligibility against a defined certification programme |

These activities are related but are not interchangeable.

---

## 4. WFA Certification Pathways

Wi-Fi Alliance provides three primary certification pathways:

1. FlexTrack
2. QuickTrack
3. Derivative

The appropriate pathway depends on the product design, its relationship to an existing Qualified Solution or certified source product, and the changes made to its Wi-Fi implementation.

### 4.1 FlexTrack

FlexTrack is intended for highly differentiated products designed from the ground up.

Characteristics:
- Extensive customisation of Wi-Fi functionality.
- Significant differences in the Wi-Fi implementation.
- Full applicable certification testing.
- Testing is completed at an Authorized Test Laboratory (ATL).

Example:

A manufacturer develops a new enterprise access point with a substantially customised Wi-Fi implementation.

FlexTrack may be appropriate.

### 4.2 QuickTrack

QuickTrack is intended for eligible end products based on Qualified Solutions.

A Qualified Solution is a collection of Wi-Fi components that has already completed applicable Wi-Fi Core and Conformance testing.

QuickTrack allows targeted modifications to Wi-Fi components and functionality, reducing repeated testing.

Characteristics:
- Based on an existing Qualified Solution.
- Allows eligible targeted modifications.
- Requires testing according to the nature of the changes.
- Testing may take place at an approved member laboratory or ATL, depending on programme requirements.

Depending on the changes, testing may include:
- QuickTrack Conformance testing.
- Core and Conformance testing.
- A subset of applicable Core tests.

Example:

A manufacturer develops an end product using an existing Qualified Solution and makes eligible changes to its product design.

QuickTrack may reduce the amount of repeated certification testing.

**Important:** Using an already-qualified chipset does not automatically make every product eligible for QuickTrack. The Qualified Solution, changes, and applicable programme rules must be verified.

### 4.3 Derivative

Derivative certification is intended for eligible products derived from an existing certified source product.

Typical characteristics:
- Uses an identical eligible Wi-Fi design.
- Retains the applicable Wi-Fi component combination and certification scope.
- Does not introduce changes that invalidate derivative eligibility.
- Generally does not require additional certification testing.

Example:

A manufacturer releases multiple product models using the same certified Wi-Fi design, such as different television models using the same Wi-Fi module.

### 4.4 Comparison

| Feature | FlexTrack | QuickTrack | Derivative |
|---|---|---|---|
| Product basis | Highly differentiated product | Qualified Solution | Existing certified source product |
| Wi-Fi changes | Extensive customisation possible | Eligible targeted changes | Must retain applicable eligibility |
| Testing | Full applicable testing | Targeted testing | Generally no additional testing |
| Testing location | ATL | Approved member laboratory or ATL | No additional testing generally required |
| Purpose | Full certification | Reduce repeated testing | Extend eligible existing certification |

---

## 5. Certification Terminology

### ATL: Authorized Test Laboratory

A laboratory authorized to conduct applicable Wi-Fi Alliance certification testing.

### MCTL: Member Conformance Test Laboratory

A Wi-Fi Alliance member's internal laboratory approved for applicable conformance testing.

### STL: Solution Test Laboratory

A laboratory involved in testing qualified Wi-Fi solutions under applicable programme arrangements.

### CID: Certification Identification

A certification identifier associated with a Wi-Fi Alliance certification application or product, as applicable.

### Qualified Solution

A collection of Wi-Fi components that has completed applicable Wi-Fi Core and Conformance testing and can serve as the foundation for eligible QuickTrack products.

---

## 6. Typical Certification Lifecycle

The exact workflow varies by certification programme and pathway. A typical process includes:

### Step 1: Product and Capability Identification

Identify:
- Product category.
- Device role: AP or Station.
- Supported Wi-Fi generations.
- Supported frequency bands.
- Security capabilities.
- Supported certification features.
- Hardware, firmware, and driver versions.

### Step 2: Certification Pathway Selection

Determine eligibility for:
- FlexTrack.
- QuickTrack.
- Derivative.

### Step 3: Testbed Preparation

Prepare the test environment:
- DUT.
- Reference access points and stations.
- Test controller.
- Wireless sniffer.
- Authentication infrastructure.
- Traffic endpoints.
- Required software and firmware.

### Step 4: Pre-Certification Testing

Validate the test environment and device readiness before formal testing.

### Step 5: Formal Certification Testing

Execute the applicable test cases, record actual results, and collect evidence.

### Step 6: Failure Investigation

Investigate failures using:
- OTA packet captures.
- DUT logs.
- AP logs.
- Authentication server logs.
- Automation logs.
- Network configuration.

### Step 7: Retesting

After a fix, repeat the failed test and perform relevant regression checks.

### Step 8: Result Review

The applicable results are submitted and reviewed under the certification programme.

Certification is granted only when the applicable requirements are satisfied.

---

## 7. Responsibilities of a Certification Engineer

A certification engineer typically performs the following activities:

1. Understand the product's Wi-Fi capabilities.
2. Understand the applicable certification programme.
3. Prepare and configure the testbed.
4. Configure DUTs and reference devices.
5. Execute certification test cases.
6. Monitor test execution.
7. Capture and analyse OTA traffic.
8. Analyse DUT, AP, and server logs.
9. Investigate test failures.
10. Reproduce and isolate issues.
11. Coordinate with development teams.
12. Document failures and supporting evidence.
13. Perform retesting and regression testing.

A good certification engineer should be able to explain:
- Expected behaviour.
- Actual behaviour.
- Exact failure stage.
- Supporting packet or log evidence.
- Whether the failure is DUT-related, infrastructure-related, or automation-related.

---

## 8. Wi-Fi Certification Testbed Architecture

A testbed contains the components required to configure devices, execute tests, and observe wireless behaviour.

### 8.1 DUT: Device Under Test

The product being evaluated.

Examples:
- Access point.
- Smartphone.
- Laptop.
- Zebra handheld.
- Wireless adapter.

### 8.2 Reference Access Point

A known AP used to evaluate client behaviour.

### 8.3 Reference Station

A known Wi-Fi client used to evaluate AP behaviour.

### 8.4 UCC / Test Controller

The Unified CAPI Console (UCC) is the overall control console used with the Wi-Fi Test Suite.

It processes test input files containing CAPI commands and directs commands to the appropriate devices through the control network.

### 8.5 Wireless Sniffer

Captures over-the-air frames for protocol analysis.

### 8.6 Authentication Server

Used for enterprise authentication scenarios.

Examples:
- RADIUS.
- EAP-TLS.
- PEAP.

### 8.7 Traffic Endpoint

Used to generate or receive traffic.

Examples:
- iPerf server.
- Traffic generator.
- Network test server.

### 8.8 Control Network vs Test Network

The control network carries device management and automation communication.

The test network carries the wireless traffic being evaluated.

Separating these functions helps reduce unnecessary interference with test measurements and supports independent test control.

The exact physical and logical separation depends on the testbed design.

---

## 9. DUT, STAUT, and APUT

### DUT

Device Under Test: the general term for the product being evaluated.

### STAUT

Station Under Test: the device being tested in the Wi-Fi client role.

Example: Zebra handheld connecting to a reference AP.

### APUT

Access Point Under Test: the device being tested in the AP role.

Example: Wi-Fi router being tested with a reference client.

---

## 10. Certification Test-Case Structure

A test case defines what must be tested, how to execute it, and what result is expected.

Common fields:
1. Test Case ID.
2. Test Case Name.
3. Objective.
4. Preconditions.
5. Testbed Configuration.
6. Test Steps.
7. Expected Result.
8. Actual Result.
9. Pass/Fail Status.
10. Logs and Evidence.

### Example: WPA3-Personal Connectivity Test

**Objective:** Verify that a DUT can establish a secure WPA3-Personal connection with a compatible AP.

**Preconditions:**
- AP supports WPA3-Personal.
- DUT supports the required WPA3 capability.
- Correct SSID and credentials are configured.
- Testbed is operational.

**Test steps:**
1. Configure the AP for WPA3-Personal.
2. Enable the DUT's wireless interface.
3. Scan for the configured SSID.
4. Select the network.
5. Enter the credentials.
6. Observe the SAE exchange.
7. Observe association.
8. Observe the EAPOL four-way handshake.
9. Verify successful connection.
10. Verify IP assignment.
11. Test network connectivity.

**Expected result:**

The DUT discovers the SSID, completes the required security procedure, associates successfully, obtains network configuration, and communicates with the network.

**Evidence:**
- OTA capture.
- DUT logs.
- AP logs.
- DHCP logs.
- Automation output.

---

## 11. Wi-Fi Connection Lifecycle

A Wi-Fi connection involves multiple stages.

1. Discovery.
2. Authentication.
3. Association.
4. Security establishment.
5. IP configuration.
6. Network connectivity.

### 11.1 Discovery

The client discovers available networks.

Important frames:
- Beacon.
- Probe Request.
- Probe Response.

### 11.2 Authentication

The client performs the required authentication procedure.

WPA2-Personal uses the applicable 802.11 authentication procedure and subsequent security key establishment.

WPA3-Personal uses SAE before association and the subsequent four-way handshake.

### 11.3 Association

The client requests to join the AP.

Important frames:
- Association Request.
- Association Response.

Inspect the association status code and capability compatibility.

### 11.4 Security Establishment

For WPA2/WPA3-Personal, the EAPOL four-way handshake establishes session keys after the applicable authentication and association procedures.

For enterprise networks, an additional EAP authentication exchange takes place, typically involving a RADIUS server.

### 11.5 IP Configuration

After wireless connectivity and security establishment, the client normally obtains IP configuration through DHCP.

DHCP DORA:
1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

### 11.6 Network Connectivity

Verify:
- IP address.
- Subnet mask.
- Default gateway.
- DNS server.
- Gateway reachability.
- DNS resolution.
- Application connectivity.

Successful association does not automatically mean successful IP connectivity.

---

## 12. Wi-Fi Security: WPA2, WPA3, and Enterprise Authentication

### 12.1 WPA2-Personal

Uses a pre-shared key (PSK).

The client and AP use the configured credentials to establish secure communication through the applicable key-management procedure.

### 12.2 WPA3-Personal

Uses SAE (Simultaneous Authentication of Equals).

Key points:
- Password-authenticated key exchange.
- Improved protection against offline password guessing compared with WPA2-Personal.
- SAE takes place before association.
- The four-way handshake follows.
- PMF is required for WPA3-Personal certification requirements.

### 12.3 WPA2/WPA3-Enterprise

Uses IEEE 802.1X/EAP-based authentication.

A RADIUS server commonly participates in the authentication process.

Examples:
- EAP-TLS.
- PEAP.

### 12.4 EAP-TLS

Uses certificates for mutual authentication in typical deployments.

Both the client and authentication server establish trust using certificates.

### 12.5 PEAP

Protected EAP establishes a protected TLS tunnel for inner authentication.

The inner authentication method depends on the deployment.

### 12.6 PMF: Protected Management Frames

PMF protects certain robust management frames against forgery and selected forms of disruption.

It is defined by IEEE 802.11 and is associated with 802.11w.

PMF is mandatory for WPA3-Personal certification requirements. Its requirements in other configurations depend on the security mode and applicable programme.

---

## 13. Wireshark and OTA Packet Analysis

OTA means Over-the-Air capture.

A wireless sniffer captures frames transmitted over the air so engineers can inspect actual wireless communication.

### Important Wi-Fi Frames

| Frame | Purpose |
|---|---|
| Beacon | AP advertises its network |
| Probe Request | Client searches for a network |
| Probe Response | AP responds to a probe |
| Authentication | 802.11 authentication exchange |
| Association Request | Client requests association |
| Association Response | AP accepts or rejects association |
| Deauthentication | Terminates an authenticated relationship |
| Disassociation | Terminates an association |
| EAPOL | Carries EAP or key-management exchanges |
| Data | Carries data traffic |

### Useful Wireshark Display Filters

```text
wlan
```
Displays wireless frames.

```text
wlan.fc.type_subtype == 0x08
```
Beacon frames.

```text
wlan.fc.type_subtype == 0x04
```
Probe Request frames.

```text
wlan.fc.type_subtype == 0x05
```
Probe Response frames.

```text
eapol
```
EAPOL traffic.

```text
dhcp
```
DHCP traffic in current Wireshark versions.

```text
bootp
```
Alternative filter used in older Wireshark versions and some DHCP analysis workflows.

```text
dns
```
DNS traffic.

```text
icmp
```
ICMP traffic.

### Troubleshooting with Wireshark

Check:
1. Did the client discover the SSID?
2. Did authentication begin?
3. Was authentication successful?
4. Did association succeed?
5. Was the expected security exchange completed?
6. Did the four-way handshake complete?
7. Did DHCP begin?
8. Did the client receive a DHCP ACK?
9. Did the client communicate with the gateway?

**Note:** Encrypted payloads may not be readable without the appropriate keys and capture conditions. Always correlate packet captures with DUT, AP, and server logs.

---

## 14. Practical Troubleshooting: Zebra Handheld Discovers SSID but Cannot Connect

### Scenario

A Zebra handheld discovers an SSID but cannot establish a connection.

This indicates that network discovery is working, but the failure may occur during authentication, association, security establishment, or IP configuration.

### Step 1: Verify Discovery

Check:
- Correct SSID.
- Band and channel.
- RSSI.
- Beacon and Probe Response frames.
- Advertised security configuration.

Tools:
- Wireshark.
- Zebra device diagnostics.
- AP logs.

### Step 2: Verify Authentication

Check:
- WPA2/WPA3 compatibility.
- Authentication procedure.
- SAE exchange for WPA3-Personal.
- Authentication status and rejection details.

### Step 3: Verify Association

Inspect:
- Association Request.
- Association Response.
- Status code.
- Supported capabilities.
- Security compatibility.
- AP logs.

### Step 4: Verify Security Establishment

For WPA2/WPA3-Personal:
- Inspect EAPOL four-way handshake.
- Check missing messages, retries, and timeouts.

For enterprise authentication:
- Inspect EAP exchanges.
- Check RADIUS logs.
- Verify certificates and trust.
- Verify EAP method compatibility.
- Check credentials and server configuration.

### Step 5: Verify DHCP

Inspect DHCP DORA:
- Discover.
- Offer.
- Request.
- Acknowledge.

Check:
- DHCP server availability.
- VLAN configuration.
- DHCP scope availability.
- Relay configuration.
- DHCP timeouts.
- Valid IP address assignment.

### Step 6: Verify Network Connectivity

Check:
- IP address.
- Subnet.
- Gateway.
- DNS.
- Gateway reachability.
- DNS resolution.
- Application/server connectivity.

### Step 7: Correlate Logs

Use:
- OTA packet capture.
- Zebra device logs.
- AP logs.
- RADIUS logs.
- DHCP logs.
- Automation logs.

Correlate timestamps to isolate the exact failure point.

### Interview Answer

If a Zebra handheld discovers the SSID but fails to connect, I would troubleshoot the complete connection lifecycle.

First, I would verify discovery using Beacon and Probe Response frames and check the band, channel, RSSI, and advertised security configuration.

Next, I would inspect authentication and association exchanges, including Association Request and Association Response status codes.

Then I would investigate security establishment. For WPA2/WPA3-Personal, I would inspect the EAPOL four-way handshake and, for WPA3-Personal, the SAE exchange. For enterprise networks, I would inspect EAP exchanges and RADIUS logs.

If wireless connectivity succeeds, I would verify DHCP DORA and check whether the device receives a valid IP address, gateway, and DNS configuration.

Finally, I would test gateway reachability and DNS resolution and correlate the OTA capture with device, AP, authentication, DHCP, and automation logs.

---

## 15. Certification Failure Categories

A failed test does not automatically indicate a DUT firmware defect.

### Testbed Problems
- Incorrect reference device configuration.
- Wrong channel or band.
- Incorrect SSID or security settings.
- Sniffer not capturing the required channel.
- Controller communication failure.

### DUT Configuration Problems
- Incorrect credentials.
- Wrong security mode.
- Unsupported capability configuration.
- Incorrect firmware or driver version.

### RF Problems
- Weak signal.
- Interference.
- Channel congestion.
- Incorrect channel configuration.

### Protocol Problems
- Incorrect authentication behaviour.
- Association rejection.
- Incomplete security handshake.
- Unexpected retransmissions or timeouts.

### Enterprise Authentication Problems
- Invalid certificates.
- Certificate trust failure.
- Incorrect EAP configuration.
- RADIUS rejection.

### IP/Network Problems
- DHCP failure.
- Incorrect VLAN.
- Gateway issue.
- DNS failure.
- Routing issue.

### Automation Problems
- Incorrect test parameters.
- Script failure.
- Controller communication issue.
- Incorrect result interpretation.
- Timing or synchronisation issue.

### Recommended Debugging Approach

Always distinguish:
1. Test setup failure.
2. DUT configuration failure.
3. DUT implementation failure.
4. Reference device or infrastructure failure.
5. Automation failure.

---

## 16. Certification Failure Reporting

A useful failure report should contain:

- Test case ID and name.
- Product model.
- Hardware revision.
- Firmware and driver version.
- Test environment.
- Reference device details.
- Test configuration.
- Preconditions.
- Steps to reproduce.
- Expected result.
- Actual result.
- Failure timestamp.
- OTA capture.
- DUT/AP/server logs.
- Reproducibility.
- Initial technical observations.

### Example

**Title:** WPA3-Personal connection fails during security establishment.

**Expected Result:** DUT completes the required WPA3-Personal security procedure and establishes a secure connection.

**Actual Result:** DUT discovers the SSID and completes association, but the EAPOL four-way handshake does not complete.

**Evidence:**
- OTA packet capture.
- DUT connection logs.
- AP logs.
- Test execution timestamp.

**Initial Investigation:** Correlate the EAPOL exchange with AP logs to identify the missing message or response and establish whether the failure is reproducible.

Do not declare the root cause until the evidence supports it.

---

## 17. Sigma Test Automation Framework: Introduction

The Wi-Fi Test Suite is an automation environment used in Wi-Fi testing and certification workflows.

The Unified CAPI Console (UCC) acts as an overall control console for the Wi-Fi Test Suite.

UCC processes test input files containing CAPI commands and directs commands to appropriate devices through the control network.

A Sigma Agent is a software component that must be integrated with the device platform for the applicable automation framework. It allows the test framework to request device actions through supported commands.

### Important concepts

- Wi-Fi Test Suite (WTS).
- Unified CAPI Console (UCC).
- CAPI commands.
- Sigma Agent.
- Device Under Test integration.
- Control network.
- Test execution and result collection.

### High-Level Workflow

1. The test framework selects a test procedure.
2. The UCC processes the corresponding test commands.
3. Commands are sent to the appropriate device through the control network.
4. The DUT's integrated automation interface handles the supported command.
5. The DUT performs the requested action.
6. The test equipment observes and evaluates the resulting behaviour.
7. Results and evidence are collected.

### Important Distinction

The Sigma automation framework controls and coordinates test execution. Wi-Fi protocol validation still depends on observing the actual device behaviour and evaluating the required test results.

A failure in automation does not automatically mean the DUT has failed the Wi-Fi protocol requirement.

### Further Study

The following topics require a dedicated practical session:

- Sigma architecture and components.
- UCC installation and configuration.
- CAPI command structure.
- Sigma Agent architecture.
- DUT integration and platform porting.
- Control-network communication.
- Test execution workflow.
- Automation logs and debugging.
- Distinguishing automation failures from protocol failures.

This introduction is not a substitute for the complete Sigma framework documentation or hands-on practice.

---

## 18. Interview Questions and Model Answers

### Q1. What is the primary purpose of the Wi-Fi Alliance?

The Wi-Fi Alliance develops certification programmes that evaluate Wi-Fi products against applicable requirements to promote interoperability and consistent implementation across manufacturers.

### Q2. What is the difference between IEEE 802.11 and WFA?

IEEE 802.11 defines WLAN technical standards. WFA develops certification programmes and evaluates products against applicable requirements to promote interoperability.

### Q3. What is the difference between conformance and interoperability testing?

Conformance testing checks whether a device follows applicable technical and programme requirements. Interoperability testing verifies whether devices from different manufacturers can communicate and work together.

### Q4. Explain FlexTrack, QuickTrack, and Derivative.

FlexTrack is for highly differentiated products requiring full applicable testing. QuickTrack is for eligible products based on Qualified Solutions and allows targeted testing depending on changes. Derivative applies to eligible products derived from an existing certified source product without changes that invalidate its certification scope.

### Q5. What is the difference between DUT, STAUT, and APUT?

DUT is the general term for a device under evaluation. STAUT identifies a Station Under Test, while APUT identifies an Access Point Under Test.

### Q6. Why are control and test networks separated?

The control network carries management and automation traffic, while the test network carries the wireless traffic under evaluation. Separating their functions supports independent test control and helps prevent unnecessary management traffic from affecting measurements.

### Q7. How would you troubleshoot a Zebra handheld that discovers an SSID but cannot connect?

I would check discovery, authentication, association, security establishment, DHCP, and network connectivity in sequence. I would inspect relevant OTA frames and correlate packet captures with device, AP, authentication server, DHCP, and automation logs.

### Q8. What is an OTA capture?

An Over-the-Air capture records wireless frames transmitted between Wi-Fi devices and helps investigate discovery, authentication, association, security exchanges, retransmissions, and protocol behaviour.

### Q9. What is the purpose of a wireless sniffer?

A wireless sniffer captures and analyses Wi-Fi frames so an engineer can observe actual over-the-air communication and investigate protocol-level failures.

### Q10. What is a Qualified Solution?

A Qualified Solution is a collection of Wi-Fi components that has completed applicable Wi-Fi Core and Conformance testing and can serve as the foundation for eligible QuickTrack products.

### Q11. What is an ATL?

An Authorized Test Laboratory is a laboratory authorized to conduct applicable Wi-Fi Alliance certification testing.

### Q12. Does successful association mean full network connectivity?

No. Association establishes the wireless relationship at the 802.11 level. The device must still complete security establishment and obtain valid IP configuration before normal network communication.

### Q13. What is the purpose of UCC?

The Unified CAPI Console provides the overall control console for the Wi-Fi Test Suite. It processes CAPI command input files and directs commands to the appropriate devices through the control network.

### Q14. What is a Sigma Agent?

A Sigma Agent is an automation component integrated with the device platform to support commands used by the Wi-Fi testing framework to control the DUT.

---

## 19. Key Takeaways

1. IEEE 802.11 defines WLAN technical standards; WFA develops certification programmes.
2. Certification validates requirements within a defined programme scope.
3. Conformance and interoperability testing have different objectives.
4. FlexTrack is intended for highly differentiated products.
5. QuickTrack uses eligible Qualified Solutions as its foundation.
6. Derivative applies to eligible products derived from existing certified source products.
7. QuickTrack testing scope depends on the changes and applicable programme rules.
8. DUT is the general device-under-test term.
9. STAUT means Station Under Test.
10. APUT means Access Point Under Test.
11. OTA captures help investigate actual wireless protocol behaviour.
12. Successful SSID discovery does not prove authentication success.
13. Successful association does not prove IP connectivity.
14. WPA3-Personal uses SAE.
15. EAP-TLS and PEAP are enterprise authentication methods.
16. DHCP follows Discover, Offer, Request, Acknowledge.
17. Correlate packet captures with device, AP, authentication, DHCP, and automation logs.
18. Always investigate the testbed before attributing a failure to the DUT.
19. Sigma automation controls and coordinates test execution; it does not replace protocol-level verification.

---

## Disclaimer

This document is an independently prepared technical learning resource. It is not an official Wi-Fi Alliance publication and does not represent formal certification experience.

Certification requirements, test cases, and available pathways are subject to the current Wi-Fi Alliance programme documentation.
