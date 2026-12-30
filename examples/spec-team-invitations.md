# Spec: Team invitations

Status: agreed | Owner: Priya, product | Last changed: 2026-12-27

## 1. Why
Every user of our project tracker signs up alone, and support moves them into the
right team by hand. That is about 40 tickets a week, and new people wait a day.
We'll know it works when: support moves fewer than 5 people a week by hand.

## 2. Behavior
- B1. When an admin enters an email address and picks a role, we send an invitation. Check: the email arrives, and the invitation is listed as pending.
- B2. When the person opens the link and signs up or signs in, they join the team with that role. Check: they land on the team's project list.
- B3. When an admin resends an invitation, the old link stops working. Check: the old link shows "This link was replaced".
- B4. When an admin cancels an invitation, the link stops working at once. Check: the link shows "This invitation was canceled".
- B5. When someone joins, the team pays for one more seat from that day. Check: the next invoice shows the seat and the date.

## 3. When things go wrong
- E1. If a link is older than 7 days, it shows who to ask for a new one.
- E2. If the address already belongs to a team member, no email is sent and the admin sees "Already in this team".
- E3. If the person signs in with a different address than the invited one, they don't join. The page names the invited address with most letters hidden.
- E4. If two admins invite the same address, there is one invitation, with the role that was picked last.

## 4. Not included
- Single sign-on. Look at it again when a customer with more than 200 seats asks.
- Importing a list of people. Look at it again when teams invite more than 20 people at once.
- Guest access. Look at it again after we have decided what a guest pays.

## 5. Must stay as it is
- People who already have an account keep their projects when they join a team.
- The public sign-up page and its address.
- Prices, and how existing seats are billed.

## 6. Undecided
Stop and ask before building anything that depends on these.
- U1. Can a person belong to two teams? Affects: B2.
- U2. Does a pending invitation reserve a seat if the plan has a seat limit? Affects: B1, B5.

## 7. Tasks
- [ ] T1. Store invitations with address, role, status and expiry. Covers: E1, E4. Done when: tests cover a second invitation to the same address.
- [ ] T2. Let admins invite, resend and cancel. Covers: B1, B3, B4, E2. Done when: a replaced and a canceled link are both refused.
- [ ] T3. Join from the link. Covers: B2, E1, E3. Waits for: U1.
- [ ] T4. Bill the new seat. Covers: B5. Waits for: U2.
