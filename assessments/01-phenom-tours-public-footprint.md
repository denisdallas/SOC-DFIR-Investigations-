# Phenom Tours & Travel — Public-Footprint Security Context Review

> **Classification:** Public-source defensive research  
> **Review date:** 7 December 2026  
> **Researcher:** Denis Dallas  
> **Authorisation context:** The organisation has authorised its inclusion in this research portfolio. This report is limited to passive review of publicly accessible sources.

## 1. Executive summary

Phenom Tours & Travel is presented on its public website as a Uganda-based tour operator offering birding, primate, wildlife and community safaris across East Africa. Its public-facing digital footprint includes a marketing website, published business contact channels and an enquiry journey for prospective travellers.

The Uganda Tourism Board's public licensed-operator directory lists **PHENOM TOURS AND TRAVEL** and displays licence number **UTB/RTT/TO/2026/102600**. This is a public registry observation, not an independent assessment of licence validity beyond the registry entry.

This review identifies the publicly visible business channels and translates them into defensive security considerations. It does **not** identify or claim a breach, exposed customer record, vulnerable service, compromised account or security incident.

## 2. Scope and method

### Included
- Public pages on `phenomtoursandtravel.net`.
- Public business information published by Phenom Tours & Travel.
- The Uganda Tourism Board's public licensed-tour-operator directory.
- Defensive threat modelling based on the business functions visible in those sources.

### Excluded
- Authenticated areas, employee or customer accounts, and non-public systems.
- DNS enumeration, port or vulnerability scanning, endpoint probing, form submission, password testing, exploitation or bypass attempts.
- Access to customer, traveller, payment or employee information.
- Verification of internal security controls, vendor configurations or cloud account settings.

The review used ordinary public web pages and public registry information. No contact form was submitted and no account was created.

## 3. Public-source observations

| ID | Observation | Source | Confidence and limitation |
|---|---|---|---|
| PHT-OS-01 | The official website describes Phenom as a Uganda-based tour company offering birding, primate, wildlife and community travel experiences. | [Official About page](https://phenomtoursandtravel.net/about) | High confidence that this is the site's published description; not independent verification of operations. |
| PHT-OS-02 | The public contact page lists a phone/WhatsApp contact, a business email and Entebbe as the business location. | [Official Contact page](https://phenomtoursandtravel.net/contact) | High confidence that these details are published; contact details can change. |
| PHT-OS-03 | The public contact page lists an enquiry form with travel-planning fields and describes preparing an enquiry email. The page states that this opens the visitor's email application and that data is not stored automatically. | [Official Contact page](https://phenomtoursandtravel.net/contact) | High confidence as a page observation at review time; this does not establish how every production form, mail provider or downstream system behaves. |
| PHT-OS-04 | The Uganda Tourism Board's public directory lists PHENOM TOURS AND TRAVEL with licence number UTB/RTT/TO/2026/102600. | [UTB licensed operators directory](https://qasystem.utb.go.ug/display-licenced/tour-operators?page_num=172) | High confidence that the directory displays the entry; the report does not independently validate licence status with the regulator. |

## 4. Exposed business functions and defensive considerations

These are **risk areas to validate with the system owner**, not confirmed vulnerabilities.

### Website and domain
The public website is a primary trust and information channel. A defensive review by the owner should maintain domain registrar and DNS account protections, HTTPS renewal monitoring, administrative MFA, least-privilege access, software patching and change monitoring.

### Traveller enquiry and communications
The published enquiry channel may receive travel dates, contact details, itinerary preferences and other personal information. The organisation should document where enquiries are delivered, who can access them, how long they are retained and how deletion requests are handled. Mailbox MFA, anti-phishing controls, SPF/DKIM/DMARC review and alerting for forwarding-rule changes are appropriate controls to validate.

### Public business identity
Published contact details and business-registration information can be copied into impersonation attempts. Staff should have a known process for verifying supplier, payment-detail and itinerary-change requests through a second trusted channel.

## 5. Prioritised defensive recommendations

1. **Protect business email:** enforce MFA, review recovery methods and forwarding rules, and verify SPF, DKIM and DMARC configuration using an authorised DNS review.
2. **Protect administrative access:** enable MFA for the domain registrar, hosting platform, CMS and any business email administration; use named accounts and least privilege.
3. **Map enquiry data flows:** document the website-to-mailbox path, processors, access roles, retention period and privacy notice.
4. **Monitor the public web presence:** maintain HTTPS expiry and domain-renewal alerts, change monitoring and a tested backup/restore process.
5. **Reduce impersonation risk:** publish a clear process for confirming changes to bank details, supplier instructions and booking communications.
6. **Prepare incident response:** retain relevant mail, website, hosting and identity logs; define who can suspend accounts, revoke sessions and notify affected parties.

## 6. Findings status

| Category | Result |
|---|---|
| Public business footprint | Observed |
| Public enquiry channel | Observed |
| Public regulatory-directory entry | Observed |
| Confirmed technical vulnerability | None established by this review |
| Confirmed security incident | None established by this review |
| Internal control effectiveness | Not assessed |
| Customer or employee data exposure | Not assessed; no non-public data accessed |

“None established” does not mean the systems are secure. It means this passive review did not perform the testing or obtain the evidence needed to make such a claim.

## 7. Evidence register and references

Sources were accessed on 7 December 2026.

- **S-01:** https://phenomtoursandtravel.net/about — official company description.
- **S-02:** https://phenomtoursandtravel.net/contact — public contact and enquiry information.
- **S-03:** https://qasystem.utb.go.ug/display-licenced/tour-operators?page_num=172 — Uganda Tourism Board public directory entry.

## 8. Conclusion

The public footprint indicates that Phenom Tours & Travel relies on its website, business email and phone/WhatsApp channels to establish trust and receive travel enquiries. Those channels make identity protection, mailbox security, clear enquiry-data handling and domain administration important defensive priorities. No incident or technical weakness is asserted in this report.
