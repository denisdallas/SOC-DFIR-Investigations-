# Rolex Booth — Public-Footprint Security Context Review

> **Classification:** Public-source defensive research  
> **Review date:** 7 December 2026  
> **Researcher:** Denis Dallas  
> **Authorisation context:** The organisation has authorised its inclusion in this research portfolio. This report is limited to passive review of publicly accessible sources.

## 1. Executive summary

Rolex Booth is publicly represented as a food and hospitality business in Mbarara, Uganda. Its public digital footprint includes the `rolexbooth.com` website, a mobile ordering application listed on Google Play and published customer-support information. A third-party public venue listing also associates the business with Mbarara; that location detail is contextual and is not treated as a verified statement from the business owner.

The Google Play listing describes the app as a food-ordering and delivery application. Its developer-provided Data safety section displays statements about location and personal information sharing, data collection, encryption in transit and deletion requests. These disclosures should be checked and reconciled by the app owner and developer against the app's actual data flows and current privacy notice. This report does not independently verify those claims.

This review maps public business channels to defensive security considerations. It does **not** claim that Rolex Booth experienced a breach, payment compromise, account takeover, data leak or other security incident.

## 2. Scope and method

### Included
- Publicly indexed information associated with `rolexbooth.com`.
- Public Google Play listing for the Rolex Booth mobile application.
- Public business profile information used only as context.
- Defensive threat modelling based on the public ordering and customer-support footprint.

### Excluded
- Mobile-app installation, reverse engineering or runtime testing.
- API discovery, endpoint probing, DNS enumeration, port scanning or vulnerability scanning.
- Account creation, authentication testing, order placement, payment testing or form submission.
- Access to customer, staff, delivery, payment or operational data.
- Verification of internal systems, cloud services, payment processors or vendor controls.

No app was installed and no order or customer-support request was submitted.

## 3. Public-source observations

| ID | Observation | Source | Confidence and limitation |
|---|---|---|---|
| RB-OS-01 | The business has a public website at `rolexbooth.com`. | [Rolex Booth website](https://rolexbooth.com/) | High confidence that the domain is publicly referenced as the business website; this review did not inspect authenticated or backend systems. |
| RB-OS-02 | A Google Play listing describes the Rolex Booth app as a food and delivery application for viewing and ordering from the business menu. | [Google Play listing](https://play.google.com/store/apps/details?id=com.rolexbooth.user) | High confidence that the listing describes this functionality; app behavior was not tested. |
| RB-OS-03 | The Google Play listing publishes a support email and phone contact for the app. | [Google Play listing](https://play.google.com/store/apps/details?id=com.rolexbooth.user) | High confidence that these are the published listing details; ownership and current routing were not independently verified. |
| RB-OS-04 | The listing's developer-provided Data safety panel displays that location and personal information may be shared with third parties, while also displaying a “no data collected” declaration; it additionally displays encryption-in-transit and deletion-request statements. The apparent inconsistency is in the developer-provided disclosure and should be clarified by the developer, not interpreted as proof of collection or sharing. | [Google Play listing](https://play.google.com/store/apps/details?id=com.rolexbooth.user) | High confidence that these statements are displayed; the apparent tension requires clarification from the app owner/developer. The declarations are not an independent technical audit. |
| RB-OS-05 | A third-party venue directory identifies Rolex Booth as a food venue in Mbarara and links to `rolexbooth.com`. | [NovoVibe venue listing](https://novovibe.com/en/uganda/mbarara/lunch-and-dinner/rolex-booth) | Medium confidence as third-party context; not an official statement and not independently confirmed with the business. |

## 4. Exposed business functions and defensive considerations

These are **risk areas to validate with the system owner**, not confirmed vulnerabilities.

### Mobile ordering and customer information
An ordering application may process customer identity, contact details, delivery location, order contents and transaction metadata. The owner and app developer should maintain a data-flow inventory identifying what is collected, where it is stored, which third parties receive it, how long it is retained and how deletion requests are fulfilled.

### Data safety and privacy disclosures
The Google Play listing's displayed declarations should be reconciled with the current application behavior, privacy policy, SDK inventory and backend processing. The owner should ensure that disclosures are accurate, consistent and updated when integrations or data practices change.

### Customer support and business impersonation
Public support channels and ordering links can be imitated by fraudulent accounts or messages. Staff should verify unusual requests to change delivery details, refund destinations, payment instructions or account recovery information through a second trusted channel.

### Third-party services
The app's developer and business owner should maintain an inventory of hosting, analytics, messaging, maps, payment and delivery providers. Access should be limited, credentials rotated through a controlled process and vendor access reviewed when contracts or personnel change.

## 5. Prioritised defensive recommendations

1. **Reconcile app privacy disclosures:** compare Google Play Data safety declarations with actual SDK behavior, backend logs, privacy policy and deletion procedures.
2. **Protect customer accounts:** use secure session management, server-side authorization, rate limits, abuse monitoring and safe account-recovery workflows.
3. **Protect order and payment flows:** validate payment status server-side, prevent client-controlled price or order-state changes, and avoid storing payment-card data unless the business has an explicitly approved compliant design.
4. **Protect delivery information:** restrict access to customer addresses and order history by role; limit retention and audit staff access.
5. **Secure operational administration:** require MFA for app-store, hosting, domain, source-control and vendor accounts; separate developer and business-owner privileges.
6. **Monitor third-party dependencies:** maintain a package and SDK inventory, review security advisories and remove integrations that are no longer required.
7. **Prepare response procedures:** define how to suspend compromised accounts, revoke sessions, disable ordering integrations, preserve logs and communicate with affected customers.

## 6. Findings status

| Category | Result |
|---|---|
| Public website and app presence | Observed |
| Public ordering-app description | Observed |
| Public app support contacts | Observed |
| Public privacy/data-safety declarations | Observed; owner/developer reconciliation recommended |
| Confirmed technical vulnerability | None established by this review |
| Confirmed security incident | None established by this review |
| Backend, payment or account security | Not assessed |
| Customer or employee data exposure | Not assessed; no non-public data accessed |

“None established” does not mean the systems are secure. It means this passive review did not perform the testing or obtain the evidence needed to make such a claim.

## 7. Evidence register and references

Sources were accessed on 7 December 2026.

- **S-01:** https://rolexbooth.com/ — public business website.
- **S-02:** https://play.google.com/store/apps/details?id=com.rolexbooth.user — public app listing, app description, support information and developer-provided Data safety declarations.
- **S-03:** https://novovibe.com/en/uganda/mbarara/lunch-and-dinner/rolex-booth — third-party venue context and business website reference.

## 8. Conclusion

The public footprint suggests that Rolex Booth's digital customer journey includes a website and a mobile ordering application. The principal defensive priorities are customer-data governance, accurate app privacy disclosures, secure account and order workflows, controlled third-party access and protection against impersonation. No breach, vulnerability or data exposure is asserted in this report.
