---
name: find-restaurants
description: Finds places to eat and drink in Toronto and the Greater Toronto Area with the Dining Buddy connector. Use when someone wants a restaurant, café, bar, brunch spot, patio or takeout place there, asks where to eat for a date, birthday, group or work dinner, or wants places that fit a diet, budget, area or time, even if they don't name Dining Buddy. Not for recipes, restaurants outside the Greater Toronto Area, or placing a delivery order.
---

# Find restaurants with Dining Buddy

Dining Buddy holds restaurant listings for Toronto and the Greater Toronto Area. The connector has two tools: `search_restaurants` finds places, and `show_restaurants` shows the final picks as cards.

If the tools are missing or ask for sign-in, say so in one line, tell the person to connect Dining Buddy under Connectors, and offer to help another way. Never present other results as Dining Buddy's.

## 1. Get what the search needs

Area (or starting places), budget, party size and time change the picks most. Use what the person already said, and never ask for it again.

- If the request is clear enough to search, search first.
- If it is too open to give useful picks, ask one short question that covers what is missing.
- Never guess a diet, an allergy or a budget.

## 2. Search

Call `search_restaurants` with every need that has a field.

- **Starting places.** When people are coming from different places, send two to five of them in `startingPlaces` and leave `area` out. Never work out the middle yourself. A nearby intersection is enough. Read back the city each one was found in, and if one is wrong, search again with a clearer name.
- **Fixed lists.** Dishes, place types, mood, features, service, awards, drinks, occasion and things to avoid accept only the values in the tool's schema. Check the list before sending one.
- **Not on a list.** Put it in `lookingFor`, as one plain sentence. A baby shower is not a listed occasion, so send "A relaxed place for a baby shower". `lookingFor` changes the order of the picks and rules nothing out. Leave out names and contact details.
- **Diets and allergies.** These go in `dietary`, using its exact values. If a need isn't on that list, tell the person we can't check it. Never swap in a similar value.
- **Things to avoid.** Send what the person would rather not have in `avoid`, using its listed values. It is a preference, not a safety check, so allergies and diets still go in `dietary`.
- **Occasion.** Send one value, such as `"date_night"`, not a list.
- **Budget.** Send one number from 1 to 4, the highest price level wanted.
- **Time.** There is one format: `YYYY-MM-DD HH:MM`, 24-hour, in Toronto time, such as `"2027-12-01 19:00"`. For right now, send `"now"`. Work out the date yourself when the person says "tonight" or "Saturday". Send nothing else in this field: no weekday, time zone, "around" or meal name. A date can be from today to a year ahead.
- **Party size.** Send it whenever the person gives it.

If a search is refused, read which field was refused, correct that field and try again. Don't drop a need without saying so.

If a reply asks a question that would narrow the search, ask it only when the answer would change the picks. Send the reply's id in `followUpId` with the next search, along with every other field again.

Search again only for a different need, such as a second area. If nothing fits, loosen one need at a time and say which one.

## 3. Choose and show the picks

Choose the places that fit best, usually three to five. Then call `show_restaurants` once, with their `card_ref` values in the order to show them, before writing the answer.

## 4. Write the answer

- Say that the picks come from Dining Buddy, with a link to <https://diningbuddy.ca>.
- For each pick, say in one line why it fits this request. Skip tables, and don't repeat what a visible card already shows.
- If no cards appear, give each pick's name, area, price, hours and map link in text. Never say that cards were shown unless they were.
- Say which needs were not confirmed. Not confirmed doesn't mean no.
- Listings don't record allergens, so never call a place safe for an allergy. Tell the person to ask the restaurant.
- Use only facts from the replies. Don't add a rating, dish, price or opening time from memory.

## Using other sources

Use other sources whenever they help the person, such as for table availability or news about a closure. Name where those facts came from, so they aren't mistaken for Dining Buddy's.
