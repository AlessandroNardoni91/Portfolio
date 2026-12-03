# Short-let host budget

English | [Italiano](budget-host.it.md) | [All projects](../README.md)

Accounts and tourist tax for people who rent out apartments to tourists. The
name of the product is still to be chosen.

## Description

People who rent out one or two apartments ask the same questions in their
groups: how much tourist tax do I have to pay, and by when; what does Airbnb pay
for me and what doesn't it; how much am I really earning once the cleaning and
the bills are paid. Most of them keep the answers in a notebook or in their
head.

The product keeps the accounts clear and the tourist tax always in view, with
the amount to pay right now at the top of the page. It comes from a tool already
in use for a family apartment in Florence, where more than a year of accounts
matches, to the cent, the monthly declarations filed with the city. The next
step is to offer it to other hosts as a subscription.

## Features

Already working in the original tool:

- Income and expenses, with ready-made expense types and who paid each one.
- Bookings with the number of guests who pay the tax and of those who are
  exempt.
- Tourist tax month by month: what the host owes, what the platform collects
  and pays by itself, what has been paid, and the difference.
- A yearly and monthly summary: income, expenses, earnings, income by channel.

Planned for the first release:

- Sign-up without help, with one or more apartments, also in different cities.
- Bookings read from the calendar link of Airbnb and Booking; the host only
  adds the number of guests.
- Deadlines and reminders by email: monthly declaration, tax payment, guest
  registration within a day of arrival, yearly declaration.
- Several people on the same accounts: the owner of the subscription invites
  whoever helps, such as a co-host or an accountant.
- All the data downloadable at any time.

## Technical notes

- The tourist tax rules belong to each apartment and are data, not code: the
  product works in any city from the start, with Florence filled in already.
- No bank or platform passwords are asked for: bookings come only from the
  calendar link the platforms give every host.
- The service owner has no access to the hosts' data; when help is needed, the
  host invites them like any other helper.
- The calculations will be tested against the real data of the original tool
  before the launch.
- It is not a channel manager and gives no tax advice: it calculates and
  reminds, and the choices stay with the host and their accountant.
- Written for people who are not at ease with computers: plain words, one thing
  per screen, phone first.

## Technologies

| Area | Tools |
| --- | --- |
| Original tool | Google Sheets with a web page in Apps Script |
| Planned product | Next.js, TypeScript, Supabase, Tailwind CSS, card subscriptions, electronic invoicing |

## Status

The original tool is in use with real data. The product for other hosts is at
the design stage: requirements and product decisions are written down.
