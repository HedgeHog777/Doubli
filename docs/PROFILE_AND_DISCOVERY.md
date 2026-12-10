# Doubli — User Profiles and Discovery Interaction

**Status:** Proposed product specification  
**Scope:** Initial discovery and profile experience  
**Principle:** Familiar interaction patterns, without reproducing the engagement mechanics of swipe-first dating platforms.

## 1. Product premise

Doubli keeps recognizable social features—profiles, photos, short descriptions, interests, likes, and dislikes—but changes what they are for.

A profile helps people understand who they might meet. An activity gives them a natural reason to meet.

**People are not products to rate. Likes are signals of interest, not scores of personal value.**

## 2. Two discovery paths

The product should support two complementary paths:

### 2.1 Activity-first discovery (primary)

Users browse activities and see the people organizing or attending them.

An activity card can show:
- Activity title, category, short description.
- Date and approximate area.
- Host profile preview and photo.
- Number of participants / available places.
- Shared interests, where useful.

The primary action is to view details or request to join—not to rate the host.

### 2.2 People discovery (secondary)

Users can browse people when they want to find someone with compatible interests, even before a specific activity exists.

A person card should show:
- Main profile photo (if provided).
- Display name and optional age.
- City / approximate distance, subject to privacy settings.
- Short bio.
- A small selection of interests.
- What kinds of activities they are open to.
- Shared interests, if any.

The card should offer **Like** and **Pass** actions, but should not become an endless swipe feed. Discovery should be bounded, explainable, and controllable by the user.

## 3. Profile structure

### Required at account creation
- Account credentials or supported sign-in method.
- Display name or pseudonym.
- Confirmation that the user meets the service's minimum age requirement.

### Optional profile fields
- Profile photo(s).
- Short description / bio.
- Age or age visibility setting.
- City or broad area.
- Languages.
- Interests and hobbies.
- Preferred activity categories.
- Availability (only if the user chooses to share it).

Do not require a long questionnaire. Users should be able to create a useful profile quickly and enrich it later.

### Photos
- Photos are optional; a user must be able to use Doubli without uploading a face photo.
- Support a primary photo and a small gallery.
- Let users remove or reorder their own photos.
- Do not expose original image metadata such as GPS EXIF.
- Provide block/report tools wherever a profile can be viewed.
- Do not make photo attractiveness, photo count, or profile completeness a ranking signal.

### Bio and interests
- Keep the bio short and user-controlled.
- Interests should be selectable tags, with optional free-text detail.
- Avoid inferring sensitive traits from photos, text, or behavior.
- Users control which profile fields are public and which are visible only after a connection or accepted activity request.

## 4. Like and Pass semantics

Use clear, non-punitive semantics:

- **Like:** "I'd be open to getting to know this person / doing something together."
- **Pass:** "I'm not interested in seeing this suggestion right now."

A Pass is private. It must not notify the other person, reduce their public reputation, or appear as a negative score.

Likes are visible to their recipients immediately. The recipient can see who sent the Like and open that person's full profile without paying, matching, or completing another action.

A Like is not a hidden teaser or a monetization opportunity. Doubli must never blur the sender's photo, hide their identity, conceal the incoming-Likes list, or charge users to reveal who is interested in them.

### Mutual interest and messaging

A mutual Like creates a **Connection** and unlocks direct person-to-person messaging.

A Connection is a lightweight indication that both people are open to contact; it is not a promise, relationship status, or proof of compatibility. It does not unlock profile information that was previously hidden: the sender's profile was already visible to the recipient.

Users may review incoming Likes and decide whether to Like back. Until interest is mutual, the Like sender is visible but the personal chat remains locked. Users can still communicate in the context of an accepted activity, where activity-specific messaging is available.

The mutual-Like gate applies to opening a new personal conversation—not to seeing who expressed interest or evaluating their profile.

### Important separation

- Liking a person must not be required to request to join their public activity.
- Passing on a person must not automatically hide their activities.
- Declining an activity request is not a dislike of the person.
- Leaving or cancelling an activity must not affect a user's popularity score.
- Do not display public like counts, dislike counts, attractiveness scores, or popularity rankings.

## 5. Discovery controls

Users should be able to control:
- Approximate distance / area.
- Age range, if age is used in discovery.
- Activity categories and interests.
- Language preferences.
- Whether they appear in people discovery.
- Whether they can receive Likes or connection requests.

Location must remain approximate in discovery. Exact meeting details should be shared only when appropriate for a specific activity and with the user's consent.

## 6. Safety and abuse prevention

The initial design must include:
- Block and report actions.
- Rate limits for Likes and connection requests.
- Controls against repeated unwanted contact.
- Ability to revoke a Connection and end a conversation.
- Clear visibility and privacy settings.
- Moderation processes for reports.
- Account deletion and personal-data export as product requirements.

Safety features must remain free and must never be sold as premium benefits.

## 7. Anti-patterns explicitly out of scope

Doubli should not implement:
- Infinite swipe loops designed to maximize session time.
- Public dislike counts or negative reputation scores.
- Paid profile boosts or paid priority in discovery.
- Artificially limited Likes that can be purchased.
- Paywalls, blurred profiles, hidden identities, or paid reveals for seeing who Liked a user.
- Paid access to incoming Likes or to the ability to Like back.
- Hidden ranking rules that reward frequent use over meaningful interactions.
- Notifications designed to create anxiety or false urgency.

## 8. Suggested initial user journey

1. User creates a minimal profile.
2. User selects a few interests and activity preferences.
3. User chooses whether to appear in people discovery.
4. User discovers activities as the primary experience.
5. User may optionally browse people and Like or Pass.
6. Incoming Likes are shown with the sender's identity and full profile; the recipient decides whether to Like back.
7. A mutual Like creates a Connection and unlocks personal messaging.
8. Users can also communicate in the context of an accepted activity, where activity-specific messaging is available.
9. Either user can block, report, disconnect, or leave an activity at any time.

## 9. Product questions to validate

- Should people discovery be available immediately, or only after users have added a few interests?
- Should users be able to send a short introductory note with a Like, or should the first personal message require a mutual Like?
- How many photos should the initial gallery support?
- Which profile fields should be visible publicly versus after mutual interest?
- Should people discovery be disabled by default for new accounts?

## 10. Design test

Every profile and discovery feature should pass this question:

**Does this help people make a more informed, comfortable decision to meet—or does it merely encourage them to keep rating profiles?**

If it only drives more swipes, it does not belong in Doubli.
