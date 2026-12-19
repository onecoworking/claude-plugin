# One Coworking for Claude

Find and book workspace in Europe from a conversation with Claude. One Coworking is a European workspace
broker that lists coworking spaces and flexible offices in 300+ cities, from Berlin, Munich and Hamburg to
London, Barcelona, Madrid, Warsaw, Lisbon and Vienna.

With this plugin Claude can:

- find a coworking day pass or a meeting room near a station, an office or an address, ranked by walking
  minutes, and hand back a One Coworking booking link with the date and the number of people filled in;
- send a request for a workshop or event space (several days, several rooms, a seating layout, catering);
- work out an office brief with a team the way a broker would, shortlist spaces, and ask One Coworking for
  office quotes: One Coworking asks the spaces for today's price and availability and negotiates for the
  team, free for them (the space pays One Coworking);
- follow up on an office request and book viewings.

## What is in it

- **The One Coworking connector**: `https://www.onecoworking.com/api/mcp`, the same server as One
  Coworking's listing in Claude's connector directory. It needs no account and no API key. On claude.ai
  and in Cowork you add it under **Connectors** on this plugin's page; Claude Code connects to it directly.
- **Two skills** that tell Claude how to use it:
  - `find-a-workspace`: day passes, meeting rooms and workshop space;
  - `find-an-office`: private offices, team rooms and monthly desks, from the brief to quotes and viewings.

The plugin contains only these Markdown and JSON files. It runs no scripts, no hooks and no code on your
computer.

## Try it

- "Find a coworking day pass near Berlin Hauptbahnhof for 3 people next Tuesday."
- "We are 12 people in Munich and need a private office from March, around €8,000 a month. What are our
  options?"
- "Which spaces in Lisbon have a meeting room for 8 tomorrow afternoon?"
- "Our team works from Hamburg, Warsaw and Madrid. Where can we book day passes on one company account?"

## Your data

- **Searches, venue details, prices and booking links**: the connector receives the search details (city,
  product, team size, budget, dates, a place to be near) and the assistant's user agent. One Coworking logs
  each call without a name, email address or IP address and keeps that log for 400 days.
- **Office, meeting and event requests**: only after you agree to share them, the connector receives your
  name, company and email address and your brief, plus the IP address and user agent to prevent abuse.
  One Coworking emails you a 6-digit code; the request goes
  to One Coworking and to the spaces you chose only once you give that code back. Requests never confirmed
  are deleted after 30 days.
- **Bookings and payments** happen on www.onecoworking.com, never inside Claude.

Nothing is sent anywhere other than www.onecoworking.com. Details: the privacy policy at
https://www.onecoworking.com/privacy (section "Using One Coworking through AI assistants") and
https://www.onecoworking.com/ai-assistants.

## Support

hello@onecoworking.com · https://www.onecoworking.com

## License

MIT, see [LICENSE](LICENSE).
