# FavCircles

FavCircles is a private, trust-based recommendation network. People save their favorite
places into "circles" (curated collections) and share them with the people they know.
The `favcircles` MCP server gives you the user's own circles and places, what their
connections recommend, privacy controls, place imports, and store-owner tools.

The server sends its full instructions when it connects; follow them. The essentials:

- **Sign in first.** The first FavCircles tool call opens a browser to sign in (or create
  an account). If tools answer "unauthorized", ask the user to run `/mcp auth favcircles`.
  Never ask for a password in chat.
- **Ids come from the tools.** Get circle and place ids from `list_circles`, `get_circle`
  or `search_places` and pass them unchanged.
- **Confirm before anything that reaches other people or can't be undone.** Name the exact
  item and wait for a yes before: deleting (`delete_*` goes to trash, `permanently_delete_*`
  is final), `post_suggestion` (notifies every connection), `send_connection_request`,
  store announcements (go to every follower), and redemption codes (real loyalty points).
- **Privacy exists on circles and on each place.** Read `privacy`/`privacyMeaning` on what
  the tools return; use `get_privacy_overview` to audit and `set_privacy` to change.
- **Never invent places**, coordinates, or recommendations from people who didn't make them.
- **Imports:** the user can share a Google Maps Takeout, Mapstr, or Swarm/Foursquare export.
  You parse it, then `prepare_place_import` → user confirms → `execute_place_import`.
- **Links:** every place and circle carries an `appLink`; offer it after saving.
- If FavCircles can't do what's asked, say so and offer `request_feature`.

No account needed for `about_favcircles`, `getting_started`, `widgets_overview` and
`for_store_owners`.
