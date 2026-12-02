# GCETTS Cricket

This revision restores the original automatic PeerJS mesh synchronization behavior from the complete source supplied before the recent sync changes. The earlier forced admin-host/public-viewer-only connection logic has been reverted because it prevented the original automatic room negotiation/relay behavior.

## Sync behavior
- Both admin and public links automatically join the same fixed PeerJS room.
- The first client claims the room; another client that finds the room already claimed connects as a viewer/peer.
- State updates are relayed through the room, including live match, teams, history, awards and logo data.
- Keep at least one connected room participant online during the match. This is PeerJS peer-to-peer synchronization, not cloud database persistence.
- Cross-device sync must be tested on the deployed HTTPS website, not a local sandbox/preview environment.

## Run locally
- `npm install`
- `npm run dev`

Existing match numbering, match-history editor, admin-only editing, scorecard and original ball-by-ball scoring UI are retained from the latest project revision.
