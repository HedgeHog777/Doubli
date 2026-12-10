# Doubli — Product Vision

## 1. Product summary

Doubli is an activity-first social discovery platform. It helps people find companions for shared activities instead of judging potential connections primarily through photos and swipe-based profiles.

**Core idea:** meet through something you want to do together.

## 2. Problem

People often want to take part in an activity but lack a companion. Existing social and dating platforms commonly make discovery profile-first, while event platforms often focus on public events rather than small, spontaneous meetups between people.

Doubli explores a simpler path: describe an activity, find compatible people, and agree on the details.

## 3. Product principles

- **Activity first:** the activity is the starting point of discovery.
- **Intent over appearance:** prioritize what people want to do and when they are available.
- **Low friction:** creating or joining an activity should be straightforward.
- **Safety by design:** users need control over visibility, interaction, and reporting.
- **Local relevance:** nearby opportunities matter, but location should not expose a user's precise position.
- **No forced dating framing:** an activity can be social, practical, educational, or romantic if participants choose.

## 4. Example use cases

- Find someone to go to the cinema with.
- Find a tennis partner for the weekend.
- Visit a museum with another person.
- Practice German or another language.
- Play chess in person.
- Find a companion for a walk or a local event.

## 5. Target users

Initial audience:
- People new to a city.
- People who want to expand their social circle.
- People looking for partners for hobbies or sports.
- Students and language learners.
- People who prefer meeting through shared interests rather than profile-first dating.

## 6. MVP scope

The first usable version should focus on one complete loop:

1. A user creates an account and a basic profile.
2. A user creates an activity with a title, category, description, approximate location, date/time, and participant limit.
3. Other users discover activities using category, date, and distance filters.
4. A user requests to join an activity.
5. The host accepts or declines the request.
6. Participants can communicate after acceptance.
7. Users can cancel, block, or report when necessary.

### Explicitly out of scope for the first MVP

- Swipe-based matching.
- Complex recommendation algorithms.
- Payments and subscriptions.
- Public social feeds.
- Live streaming.
- AI-generated compatibility scores.

## 7. Key product questions

These decisions should be validated before implementation expands:

- Are activities public, approval-based, or invitation-only?
- Can an activity be recurring?
- Does the platform support one-to-one and group activities from day one?
- What minimum profile information is necessary for trust?
- How should no-shows and cancellations be handled?
- What location precision is appropriate at each stage?
- Is Doubli primarily for friendship, dating, or intentionally both?

## 8. Success signals

Early product validation should focus on behavior rather than vanity metrics:

- Activities created per active user.
- Join-request rate per activity view.
- Acceptance rate.
- Percentage of accepted activities that actually happen.
- Repeat participation.
- Reports, blocks, cancellations, and no-show rates.

## 9. Product positioning

**Doubli — Find someone to do things with.**

Not another feed to scroll. Not another profile to judge. Start with the activity.

## 10. Current status

This document defines the initial product direction and a proposed MVP. It is a working hypothesis, not a claim that the product or its user needs have been validated.


## 11. Open-source and public-interest commitment

Doubli is intended to be a fully open-source project, not a conventional venture-backed platform whose growth depends on maximizing engagement or extracting value from users.

The project should be built around a simple promise:

**The platform exists to help people connect, not to monetize their loneliness.**

This is a product and governance commitment, not merely a repository visibility setting.

### Principles

- **Open development:** source code, issue tracking, roadmap, and meaningful technical decisions should be publicly inspectable.
- **Self-hostability:** aim to make the application deployable by independent communities and operators, with documented setup and backup procedures.
- **Data respect:** do not sell personal data, build advertising profiles, or make user data the business model.
- **No engagement traps:** no artificial scarcity, manipulative notifications, pay-to-be-seen mechanics, or intentionally addictive feed loops.
- **Feature fairness:** essential safety, discovery, and communication features should not be locked behind a paid tier.
- **Transparent costs:** publish what it costs to operate the official service and how community contributions are used.
- **Community governance:** invite users and contributors to influence priorities, moderation policy, and project direction through documented processes.

## 12. Sustainability and minimal monetization

The financial goal is sustainability, not maximum revenue.

Potential funding mechanisms, in order of preference:
1. Voluntary donations and recurring community support.
2. Transparent sponsorships that do not influence ranking, recommendations, or user experience.
3. Optional paid conveniences that do not create social or safety disadvantages.
4. Cost-based fees for operating the hosted instance, where necessary and clearly disclosed.

The project should avoid:
- Selling or renting user data.
- Behavioral advertising.
- Paid boosts, visibility auctions, or ranking manipulation.
- Charging users to contact people or respond to invitations.
- Paywalling core safety features.
- Hidden fees or confusing subscription mechanics.

The official hosted service may need modest limits or optional contributions to cover infrastructure, moderation, storage, and abuse prevention. The self-hosted version should remain available under the chosen open-source license.

## 13. Trust as the competitive advantage

Doubli should compete through credibility and user trust rather than marketing spend or monetization pressure.

That requires measurable practices:
- Publicly documented privacy and moderation policies.
- Clear explanation of what data is collected and why.
- Data export and account deletion.
- Security issue reporting and responsible disclosure.
- Public changelog and transparent incident communication.
- Clear separation between community governance and any commercial sponsorship.

A useful test for every product decision:

**Would this still be a good decision if it increased user trust but generated no additional revenue?**

If not, the decision deserves scrutiny.

## 14. Open decisions

- Which license best protects the project's open-source commitment while allowing broad reuse?
- Should the official service be donation-supported, cost-based, or both?
- What governance model is realistic for a small project before a community exists?
- Which operational costs (hosting, email, moderation, abuse prevention, backups) must be covered first?
- What safeguards prevent sponsors or donors from buying influence?
