---
title: Phone Voting Petition and Research
permalink: /petition/phone-voting/
---

[Sign the Change.org petition](https://c.org/CYcPz6NM6F)

# Petition draft: A secure voting and civic information app

Live petition: https://c.org/CYcPz6NM6F

## Petition title
Let voters use a secure phone app to vote and follow Congress

## Petition text

Every eligible voter should have a practical way to cast a ballot—and an easy way to understand what elected officials are doing in our name. I’m asking Congress and state election officials to build a path toward a secure, accessible phone app that helps people follow legislation and, after careful testing, gives eligible voters an additional way to vote.

We already use electronic systems for important public services. Millions of people file taxes online, and many use .gov accounts to access sensitive services. Polling places use electronic pollbooks and ballot-marking or tabulation equipment. These examples show that government can make consequential services available electronically. They don’t settle every voting-security question, but they are a reason to design, test, and improve a modern option instead of dismissing it outright.

The app should let people easily see House and Senate votes, plain-language overviews of bills being considered, and links to official bill text and records. It should show how each representative voted on recorded votes, explain upcoming legislative steps, and make it simple to contact elected officials. Clear, accessible information can help people connect their vote to what happens afterward.

For eligible voters, verified registration and strong account checks could make mass creation of fake voter identities harder. A phone-voting system should separate identity verification from ballot choices, so no official, vendor, or app can connect a person to their selections. It should confirm that a ballot was received without revealing how the voter voted. Any system must account for stolen accounts, compromised phones, coercion, outages, and attacks that could affect many voters at once.

Those risks are design challenges to investigate openly. Require independent security testing, public threat assessments, strong authentication, privacy protections, and auditable records. AI may help spot unusual activity or discrepancies, but it should support—not replace—independent human review and public evidence. Publish the methods and results so experts and voters can assess whether the system worked.

I call on Congress, the U.S. Election Assistance Commission, and state and local election officials to create a public path to voluntary phone-voting pilots. Begin with limited jurisdictions and voters who face barriers to existing methods. Test the system under realistic conditions, publish accessibility and security findings, and expand only when independent audits show that votes remain private, accurate, and countable.

Keep paper, in-person, and mail voting available. Phone voting should add a choice, never become a requirement. If a system is unavailable or a serious problem is found, voters must have another way to cast a ballot.

A Change.org petition cannot itself override election laws. But signatures from across the country can press Congress to fund research and standards, and press state lawmakers and election officials to hold hearings and authorize pilots where lawful. Let’s make government easier to participate in and easier to understand. Sign and share this petition to support accessible voting and clear, public information about the decisions made by our representatives.

A trustworthy system also needs a security plan for the whole chain, not just the app screen. Election offices should keep voting systems on segmented networks, restrict connections to only approved services, monitor for intrusions, and maintain an offline fallback. Every software and firmware version should have a verified digital signature, a recorded version number, a documented approval process, and a way for independent testers to confirm that the code running on election equipment is the code that was tested. Updates should be logged and checked before and after each election. No vendor should be able to make a silent change.

Publish a system inventory and chain-of-custody record: which devices and software were used, who had administrative access, when updates occurred, what tests were run, and how ballots and audit records moved from capture to tabulation. Protect sensitive details that would help attackers, while making the procedures, test results, incident summaries, and audit evidence available for independent review. Keep a separate, durable record that can be checked if the network or software is challenged.

## Requested actions

1. Congress: fund independent research and direct the U.S. Election Assistance Commission to develop transparent standards for evaluating accessible remote-voting pilots.
2. Congress and legislative offices: provide a mobile-friendly, plain-language view of bills, schedules, recorded votes, and official legislative sources.
3. States and local election officials: hold public hearings and consider voluntary pilots where lawful, starting with voters who face barriers to current options.
4. Pilot administrators: publish system designs and threat assessments; commission independent security testing; separate voter identity from ballot selections; and release audit results and incident reports.
5. Preserve choice and measure results: keep paper, in-person, and mail voting available, and publicly report participation, accessibility, cost, fraud attempts, incidents, audit findings, and voter experience.

## Research notes for campaign owner (not part of petition)

- The tax-filing comparison is useful to make the case for modern, convenient government services. Be precise: tax filing is an identified transaction with records that can be corrected; elections require secret ballots and a trustworthy way to verify totals without revealing each person’s choices.
- The .gov-account argument is strongest as an anti-fraud layer: verified identities may make mass creation of fake voter accounts harder. It does not by itself prevent account takeover, coercion, malware, or service disruption.
- Electronic polling-place equipment shows that elections already use technology, but in-person equipment is controlled in supervised settings. A personal phone and home network create different conditions, so the petition calls for testing and independent review.
- Congressional roll-call votes are public and attributable to members; voter ballots must remain secret. Still, official House and Senate records can support a civic-information app that explains bills and shows how representatives voted.
- AI can help identify anomalies, but it should not be the only evidence used to certify an election. Public audit methods and independent human review are important to trust.
- Under the Constitution’s Elections Clause, states set the initial rules for congressional elections and Congress may alter them. Presidential election procedures involve a separate constitutional framework. A practical campaign should address federal officials and state decision makers.
- CISA, EAC, FBI, and NIST characterize electronic ballot return as high risk under current technology. That evidence supports a demand for transparent research and well-scoped pilots rather than a claim that risks have already been solved.
- Change.org recommends a concise title and clear, readable text that names the decision makers and requested change.

## Sources

- U.S. Constitution, Article I, Section 4, annotated by Congress: https://constitution.congress.gov/browse/article-1/section-4/
- U.S. House Clerk, legislative activity and votes: https://clerk.house.gov/Votes
- Congress.gov, bills and legislative activity: https://www.congress.gov/
- National Academies of Sciences, Engineering, and Medicine, *Securing the Vote: Protecting American Democracy* (2018): https://www.nationalacademies.org/read/25120/chapter/2
- CISA, EAC, FBI, and NIST, *Risk Management for Electronic Ballot Delivery, Marking, and Return* (2024): https://www.ic3.gov/CSA/2024/240214.pdf
- IRS, e-file options: https://www.irs.gov/filing/e-file-options
- U.S. Senate, How to find congressional votes: https://www.senate.gov/legislative/HowTo/how_to_votes.htm
- Change.org, Strong petition content: https://www.change.org/l/us/p/strong-petition-content

## Extended design notes (not part of the petition)

- **Network boundaries:** Isolate election systems from ordinary office networks and public-facing app services. Allow only documented connections, monitor network and endpoint activity, use multi-factor authentication for administrators, and rehearse an incident-response plan. Have a tested way to continue election operations if the app, internet connection, cloud provider, or identity service is unavailable.
- **Firmware and software integrity:** Maintain an inventory of hardware, firmware, operating systems, applications, and dependencies. Use signed builds and updates, secure boot or equivalent integrity checks, two-person approval for election changes, version manifests, tamper-evident logs, and pre-election/post-election verification. Publish hashes or equivalent fingerprints for approved versions where doing so does not expose sensitive operational details.
- **Independent testing:** Use accredited labs where applicable, plus independent red teams that test realistic attacks on the app, identity service, vendor environment, election-office network, and recovery process. Retest after material updates. Publish findings and remediation status, with narrow redactions for details that would enable an attack.
- **Separate identity from choices:** Authenticate eligibility, then use a privacy-preserving method to issue a one-time voting credential. Keep the credential issuance record apart from the encrypted ballot. Design so an audit can establish that one eligible voter submitted one accepted ballot without learning the voter’s selections.
- **End-to-end evidence:** Give voters a receipt that confirms inclusion without revealing their choices. Publish cryptographic or other independently checkable evidence that ballots were included and totals were computed correctly. Because a receipt cannot prove that a compromised phone displayed the voter’s intended choice, retain an independent audit path and keep existing voting options available.
- **Human-readable audit records:** Electronic logs and AI anomaly detection can help investigators, but they should not be the only evidence. Preserve durable records that bipartisan observers and independent auditors can examine. Define in advance how discrepancies trigger expanded review, a recount, or suspension of the pilot.
- **Pulitzer research as a design lesson:** The workspace’s Pulitzer credibility-check research is a useful example of why election claims need a reproducible evidence trail. It records a specific allegation, the supporting artifacts described, gaps in sample selection and method validation, and competing audit records—including reported duplicate-image and batch-sheet discrepancies. A future system should make those checks easier: publish manifests, ballot-accounting reconciliations, machine/version records, chain-of-custody logs, and documented methods so claims can be independently reproduced instead of accepted or rejected only on authority.
- **Public information layer:** Keep the civic-information features useful even if phone voting is not yet authorized. Link every plain-language bill overview and member vote to the official House, Senate, and Congress.gov source; label summaries as summaries; show the vote date and result; and provide accessible explanations of what the bill would change. This creates immediate public value while election pilots are studied.

- U.S. Election Assistance Commission, Are voting systems secure?: https://www.eac.gov/are-voting-systems-secure
- U.S. Election Assistance Commission, VVSG migration and security features: https://www.eac.gov/election-officials/voluntary-voting-system-guidelines-vvsg-migration
- CISA, Readiness and Resilience Checklist for Election Offices: https://www.cisa.gov/sites/default/files/2024-09/Readiness-and-Resilience-Checklist-for-Election-Offices-508%20%282%29.pdf
- U.S. Election Assistance Commission, Post-Election Tabulation Audit Guide: https://www.eac.gov/sites/default/files/2024-11/Post_Election_Tabulation_Audit_Guide_508.pdf
