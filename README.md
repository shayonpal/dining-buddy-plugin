# Dining Buddy

Dining Buddy finds places to eat and drink in Toronto and the Greater Toronto Area, including Mississauga, Brampton, Markham, Richmond Hill, Vaughan and Oakville. Tell Claude where, when and who's coming, in your own words.

This plugin adds the Dining Buddy connector and a skill that shows Claude how to search it well: what to ask you first, how to search for your group, and how to show the picks.

## Things you can ask

- "Quiet Italian place on Ossington for a date on Friday at 7"
- "Halal dinner for eight in Mississauga with free parking"
- "Dim sum in Markham on Sunday morning, good for kids"
- "Vegan brunch in Leslieville with a patio"
- "Somewhere between Scarborough and Etobicoke for four friends"

You can search by neighbourhood or city, cuisine or dish, price level, group size, occasion, day and time, diet, mood, features such as outdoor seating, drinks and awards. Each pick shows why it was chosen for you. Cards show the area, opening hours, price level where we have it and a map link.

## Get started

1. Add the plugin to Claude.
2. Connect Dining Buddy when Claude asks, and sign in with Google or Apple. If you're new, signing in creates your free account.
3. Ask Claude where to eat.

If you've already added the Dining Buddy connector, the plugin uses the same address. For help, see our [help page](https://diningbuddy.ca/connect/help) or email [contact@diningbuddy.ca](mailto:contact@diningbuddy.ca).

## What's inside

- **One connector**, at `https://mcp.diningbuddy.ca/mcp`, run by Dining Buddy Inc. It has two tools: `search_restaurants` finds places, and `show_restaurants` shows the picks as cards. Neither one can change your account.
- **One skill**, `find-restaurants`, which is plain written instructions for Claude.

The plugin has no scripts or hooks, and it installs nothing else on your computer.

## What it sends

When you ask for a place to eat, Claude sends Dining Buddy the details of that search, such as the area, cuisine, group size, time, dietary needs and allergies, and anything you want to avoid. It can add one sentence on what you're looking for. We send that sentence to OpenAI, without your name or account ID, to decide which matching places come first, and we don't save it. The rest of your conversation isn't sent.

We save a record of each search with your account for 12 months. For dietary needs and allergies, the record says that some were sent, not which ones. You can delete saved searches or disconnect Claude on your account page. Cards can show photos from Dining Buddy or Google, or an illustration from Dining Buddy. The [privacy policy](https://diningbuddy.ca/privacy) has the full details.

## Allergies

Our listings can't confirm that a restaurant is safe for an allergy. Always check with the restaurant.

## Licence

The files in this plugin are under the [MIT licence](LICENSE). The licence doesn't cover the Dining Buddy name, logo, service or restaurant listings. Using the service is covered by our [terms](https://diningbuddy.ca/terms).
