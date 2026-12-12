# Product and stories

## The problem

In a small clothing shop an order can start as a phone call, a WhatsApp message or a chat at the counter. Later, someone has to dig through messages to find out if it's ready. I wanted to fix just that: record the order once, see its status.

## Users (assumed)

- Store staff: add orders, update status
- Store manager: see what's pending and what's late

I didn't interview anyone, so these are my guesses. Talking to someone who actually runs a shop is the first thing I'd do next.

## Product goal

One shared place where staff record customer orders and see where each one stands.

Left out of version 1: payments, delivery partners, customer login, inventory.

## Decisions I made

| Question | Decision for v1 | Why |
|---|---|---|
| Is phone number mandatory? | No, optional | Walk-in customers sometimes don't want to give one, and a blocked save is worse than a missing number |
| What statuses can an order have? | New, Confirmed, In Progress, Ready, Delivered, Cancelled | Six is enough to answer "is it ready?" without getting fiddly |
| What is overdue? | Due date is before today and status is not Delivered or Cancelled | Simple, and it can be checked against `sample-data/orders.csv` |

These are my calls as the person playing Product Owner. In a real team I'd check them with the shop first.

## Stories

**COTSH-1 Create Customer Order (5 pts)**
As a store staff member, I want to record a customer's order so that the details aren't lost in chats.
- Customer name, item and due date are required. Phone is optional.
- Blank required fields show a clear message and the order isn't saved.
- A saved order gets an order ID and appears in the list.

**COTSH-3 View All Customer Orders (3 pts)**
As a store staff member, I want one list of all orders so that I can check status quickly.
- Each row shows order ID, customer, item, due date and status.
- Newest orders come first.
- If there are no orders, the page says so.

**COTSH-4 Update Order Status (5 pts)**
As a store staff member, I want to change an order's status so that others see the latest progress.
- Only the six statuses above can be picked.
- The change is saved and shows in the list straight away.

**Not refined yet (no points):**
- COTSH-5 Search Customer Orders: by customer name or order ID
- COTSH-6 Highlight Overdue Orders: using the overdue rule above
- COTSH-7 Daily Order Report: for the manager; format still open

I left these three unestimated on purpose. They aren't in the sprint, and I'd rather estimate them after Sprint 1 teaches me something.
