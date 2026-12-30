# One-page plan: Maple Street sale day

## What it does
Neighbors list their garage sale, and visitors see which houses are open and when.

## The one path that has to work
1. A neighbor opens the page and sees "Add my sale".
2. They enter an address, opening hours and up to three things they're selling.
3. They see their sale in the list and get a private link for changing it later.
4. A visitor opens the page and sees the open sales, earliest first.

## The first version has
- Add a sale
- See all sales with address, hours and items
- Change or remove a sale with the private link
- Hide a sale after its closing time

## The first version does not have
- A map. Add it when more than 20 sales are listed.
- Photos. Add them when at least three sellers ask.
- Accounts. Add them if people keep losing their private link.
- Payments. Not planned, because people pay in person.

## What the app remembers
- A sale: address, date, opening and closing time, up to three items, private code
- Never save: the seller's name or phone number

## Who can see and change what
- Anyone with the link can: see the list and add a sale
- Only the person with the private link can: change or remove that sale
- Only I can: remove any sale

## What should happen when
- The closing time is before the opening time: "Closing time must be after opening time"
- Someone adds an address that is already listed: show that sale and ask if they meant to change it
- There are no sales yet: "No sales yet. Add the first one."

## I'll call it done when
- I add a sale on my phone and see it on my laptop
- I can't change that sale without the private link
- A sale that closed yesterday is not in the list

## I haven't decided yet
- Should addresses be visible before sale day?
- How will I notice a fake listing?
