# Pebbledot Data-API test

A static guestbook on GitHub Pages that reads and writes a Pebbledot database through the Data API with the public (anon) key. No server of its own.

The public key may only read and add messages (Postgres GRANT plus row level security). Changing or deleting is refused, which the page checks on load.
