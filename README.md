# SOC & Digital Forensics and Incident Response Research

A defensive security research portfolio by Denis Dallas. This repository combines **public-source security-context assessments** for two named organisations with clearly labelled synthetic incident-response exercises.

The named organisations are real research subjects used with permission: [Phenom Tours & Travel](https://phenomtoursandtravel.net/) and [Rolex Booth](https://rolexbooth.com/). The public-source assessments document only what was visible in cited sources at the time of review. They do **not** claim that either organisation suffered a breach, phishing incident, intrusion, ransomware event, or data exfiltration.

## Public-source organisation assessments

| Organisation | Research focus | Report |
|---|---|---|
| Phenom Tours & Travel | Public business footprint, website enquiry channel, published contact details, and defensive control considerations | [Read assessment](assessments/01-phenom-tours-public-footprint.md) |
| Rolex Booth | Public business footprint, website and mobile ordering presence, app-store privacy disclosures, and defensive control considerations | [Read assessment](assessments/02-rolex-booth-public-footprint.md) |

These are limited, passive public-source reviews. They are not penetration tests, vulnerability scans, compliance audits, or incident investigations. No authentication testing, account enumeration, form submission, scanning, exploitation, or access to non-public systems was performed. No security weakness is asserted unless supported by an identified observation and evidence.

## Synthetic incident-response exercises

The following scenarios remain fictional training exercises. They use the named organisations only as contextualised exercise environments; **they are not reports of real incidents**.

| # | Exercise | Focus areas | Report |
|---|---|---|---|
| 01 | Phishing and Account Compromise | Email analysis, identity logs, account takeover, persistence review, containment | [Read exercise](incidents/01-phishing-account-compromise.md) |
| 02 | Ransomware and Digital Forensics | Endpoint triage, execution chain, host forensics, impact assessment, recovery | [Read exercise](incidents/02-ransomware-investigation.md) |
| 03 | Network Intrusion and Possible Data Movement | Network telemetry, authentication context, egress analysis, evidence gaps | [Read exercise](incidents/03-network-intrusion-data-exfiltration.md) |

All usernames, hosts, event records, timelines, IP addresses, external domains and indicators in these exercises are synthetic. Documentation-only IP ranges and reserved example domains are used. The exercise data is not real telemetry, and its indicators must not be used as live threat intelligence.

## Investigation and evidence principles

1. Define scope, authority, objectives, exclusions and stopping conditions before collection.
2. Preserve original evidence and record source, collector, acquisition time, method and integrity checks.
3. Normalize timestamps to UTC while retaining original timezone context.
4. Correlate independent sources before drawing conclusions.
5. Separate observed facts, reported information, inferences, assumptions and unknowns.
6. Distinguish attempted activity, confirmed access, execution, impact and data transfer.
7. Minimise personal data and redact information that is not necessary to the defensive decision.
8. Avoid threat-actor attribution unless reliable evidence supports it.

## Evidence pack and tooling

- [Evidence pack](evidence/README.md) — synthetic normalized event data and its limitations.
- [Investigation queries](queries/README.md) — defensive query examples.
- [Detection example](detections/incident-02-encoded-powershell.yml) — a lab-oriented Sigma example.
- [Timeline renderer](scripts/summarize_case.py) — render a synthetic case timeline.

Run a case timeline:

~~~sh
python scripts/summarize_case.py INC-01
~~~

Use `INC-02` or `INC-03` for the other exercises. Run regression checks:

~~~sh
python -m unittest discover -s tests -v
~~~

GitHub Actions runs the evidence-pack checks and renders the three synthetic exercises.

## Licensing

This repository separates code from portfolio content:

- **MIT** applies to the workflow, detection rule, timeline renderer, regression tests and query code. See [LICENSE-MIT](LICENSE-MIT).
- **CC BY 4.0** applies to this README, public-source assessment prose authored for this repository, synthetic incident reports, evidence guide, synthetic event dataset and explanatory prose in the query guide. See [LICENSE-CC-BY-4.0](LICENSE-CC-BY-4.0).
- For CC BY 4.0 reuse, credit **Denis Dallas, SOC & DFIR Research**, link to the repository and license, and indicate changes.

Third-party websites, logos, trademarks, app-store content and source material remain the property of their respective owners. Their inclusion as research references does not imply endorsement.

## Responsible use and limitations

This is defensive and educational research. Public-source observations are time-bound and may change. The assessments do not establish the security posture of internal systems, cloud tenants, employee accounts, vendors or mobile-app backends. Synthetic indicators are not live threat intelligence. No real personal data, credentials, malware samples or victim records are included.

## Author

**Denis Dallas**  
GitHub: [@denisdallas](https://github.com/denisdallas)
