# Sprint 1

**Dates:** 11 to 25 December 2026

**Sprint Goal:** Store staff can create an order, see all orders, and update an order's status.

I picked only the three stories needed for that basic loop. Search, overdue highlighting and the report are nice, but you can't test them until the basic loop exists. The forecast is 5 + 3 + 5 = 13 points. There's no velocity yet, so 13 is a guess.

## Board on 11 Dec

| Item | Status |
|---|---|
| COTSH-1 Create Customer Order | Done |
| COTSH-3 View All Customer Orders | In Progress |
| COTSH-4 Update Order Status | To Do |
| COTSH-9 Retro action: review acceptance criteria | To Do |

## Definition of Done

- Acceptance criteria are met
- Blank and invalid input is handled
- The rest of the order flow still works
- The product owner has seen it working

Moving a card to Done in Jira is just a tracking change. It counts as Done only when the list above is true. At the end I'll check whether the Sprint Goal was met, not just how many cards moved.

## Risks

| Risk | What I'll do |
|---|---|
| Staff use different status words | Fixed list of six statuses (see decisions) |
| Overdue rule unclear | Rule is written down; test it with the sample orders |
| API not responding | See blocker below |

## Blocker: COTSH-10, API not responding

Raised on 11 Dec. It slows down COTSH-3, because the order list needs the API.

The task is not linked to COTSH-3 in Jira yet, and it has no owner. I'll fix both. I won't mark it resolved until someone has actually confirmed the API is responding.

## Daily Scrum

I use `templates/daily-scrum.md`. I only write an entry for a day that really happened, so there are none here yet.
