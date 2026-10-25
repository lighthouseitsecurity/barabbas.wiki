# Mitigation

<p align="justify">Although the purpose of this tool is to transfer files, this section is included to provide an overview of recommended countermeasures for addressing security risks, related to the tool's usage/implications (from an offensive/attacking perspective). It should be noted that these risks are not related to the usage of this tool, exclusively, but to file transfer/data exfiltration techniques via HTTP, in general.</p>

<p align="justify">Since <i>applying preventive countermeasures</i>, to address the implied security risks, is, almost exclusively, <i>not an option</i> (disabling HTTP OS-wide), the feasible approach is to <i>apply mitigative countermeasures</i>, where relevant and possible (to <i>minimize the likelihood and impact</i> of these risks, as much as possible).
These countermeasures can be applied <i>at various abstraction layers</i> within a computer network:</p>

* System-level (i.e. at operating systems)
* Network-level (i.e. at internal/local networks)
* Network perimeter-level (i.e. at Internet interaction points)

<p align="justify">The following chapter provides a list of recommended mitigative countermeasures, per each abstraction layer mentioned. Most of these countermeasures <i>require adapting</i> to the target environment and can be <i>implemented at various degrees</i>, depending on the <i>requirements</i>, <i>interests</i>, <i>current security maturity level</i> and <i>available resources</i> of the target organization.</p>

## Recommendations

* **system-level**
  * restrict access to all OS binaries, according to the principle of least privilege [1]
    * at a minimum, ensure access to the following binaries is restricted
      * Linux - GTFOBins [2]
      * Windows - LOLBAS [3]
    * **NOTE**: if/where required, allow usage of any binaries that are required for performing business-related activities
  * restrict access to available functionality for any used management tools/utilities (e.g. PowerShell, using JEA), according to the principle of least privilege [1]
  * prevent installation of unallowed software (e.g. third party tools/utilities, (unauthorized) browser plugins)
  * restrict incoming/outgoing connections via local (i.e. system) firewall, according to the principle of least privilege [1]
  * perform system hardening (includes all previously mentioned points + additional OS-related measures)
  * perform technical IT security assessments of all production systems (desktop; server), on a regular (periodic) basis
  * implement a proven/effective endpoint Data Loss Prevention (DLP) solution
* **network-level**
  * perform network segmentation [4]
    * restrict incoming/outgoing connections, among network segments, using network-level firewall, according to the principle of least privilege [1]
  * perform internal network infrastructure penetration tests, on a regular (periodic) basis
  * implement a proven/effective network Data Loss Prevention (DLP) solution
* **network perimeter-level**
  * implement company-wide web proxy
    * implement allow-listing [5], according to the principle of least privilege [1]
  * selectively decrypt and inspect HTTP/HTTPS traffic for compliance, malware and data loss
  * monitor HTTP/HTTPS traffic via Security Information and Event Management (SIEM) solution
    * implement anomaly-based detection rules
      * monitor network traffic
      * monitor user behavior
  * perform external network infrastructure penetration tests, on a regular (periodic) basis

## References

[1] [https://en.wikipedia.org/wiki/Principle_of_least_privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege)

[2] [https://gtfobins.github.io/](https://gtfobins.github.io/)

[3] [https://lolbas-project.github.io/](https://lolbas-project.github.io/)

[4] [https://en.wikipedia.org/wiki/Network_segmentation](https://en.wikipedia.org/wiki/Network_segmentation)

[5] [https://en.wikipedia.org/wiki/Whitelisting](https://en.wikipedia.org/wiki/Whitelisting)