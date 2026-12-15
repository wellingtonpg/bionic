# Why Bionic?

This document explains the problem Bionic addresses and why it matters. For an overview of the project, see the [README](../README.md).

## The problem

Banking, phone networks, airline booking, online shopping and streaming all run on large fleets of computers. When one of these *production* systems slows down, returns errors or stops, engineers call it an **incident**. **Incident remediation** is what they do to restore service: restart a failed component, move traffic to healthy machines, undo a recent change, renew an expired certificate.

In most organisations this is still done by hand. An engineer is paged, compares data from several monitoring tools, works out what state the systems are in, applies a fix, and then watches to see whether it worked. This is slow and error-prone, and it gets harder as systems grow and more teams change them at once.

Automating these steps is not enough on its own. An automated action that is not checked can turn a small incident into a large one. Remediation has to be **safe**: every automated step must be verified, and automation must stop and hand over to an engineer when it is not working.

## Outages are expensive, and many are self-inflicted

- **AT&T, February 2024.** A faulty network configuration change caused a nationwide wireless outage of at least 12 hours. It affected more than 125 million devices and blocked more than 92 million calls, including more than 25,000 calls to 911. Undoing the change took close to two hours. The FCC found that testing changes before and after deployment, along with a documented rollback plan, could likely have prevented or reduced the outage.
- **CrowdStrike, July 2024.** A faulty software update took down Windows machines worldwide. Delta Air Lines alone reported about 7,000 cancelled flights and about $380 million in lost revenue.
- **AWS us-east-1, October 2025.** A defect in the automation that manages DNS records for Amazon DynamoDB disrupted many AWS services for about 14.5 hours.

None of these was an attack. Each one started with a change or an automated action that was not safely checked or contained. That is the risk Bionic is designed to address.

## Routine maintenance is becoming constant

An expired TLS certificate disrupted O2's UK mobile network for almost 23 hours in 2018. In the 2017 Equifax breach, an expired certificate left a traffic-inspection tool unable to see the attackers.

Under CA/Browser Forum rules adopted in 2025, the maximum lifetime of a public TLS certificate is shrinking in steps from 398 days to **47 days** by March 2029. Every certificate will then need replacing about eight times a year. At that rate, automated renewal that confirms each new certificate is in use is no longer a convenience. Systems will not stay reliable without it.

## AI is increasing the rate of change and the rate of failure

Google's DORA research has linked higher AI adoption with lower software delivery stability in both 2024 and 2025: without strong controls, more changes mean more instability. When changes reach production faster, organisations need ways to detect and resolve the failures they cause just as quickly, and safely.

## Downtime is a cost to the whole economy

Industry studies estimate that unplanned downtime costs the world's largest companies hundreds of billions of dollars a year, and they consistently name human error as a leading cause. Recent U.S. federal policy, including Executive Order 14028 and *America's AI Action Plan*, treats rapid incident response and recovery as essential to economic and national security.

## Why open source

Bionic aims to make safe remediation available to **any** organisation. It is not built as a custom service for each customer. It is an open-source framework that teams can adopt and adapt for their own systems. In the long term, the goal is to move the project to a neutral open-source foundation, such as the Cloud Native Computing Foundation (CNCF), so that no single company controls it.
