## SSL and External Web Server Requirement

Twitch's API can only operate over port 443. This limitation creates a potential conflict between Celeste and a user's personal web server should they be running one with SSL enabled. I didn't want Celeste running on standard ports such as 80 or 443 for this reason, so requests for Celeste must be proxied to the application's port (default of 4443) by a separate application, usually a web server.

## Commands & Redemptions

These two concepts will be kept separate (with the exception of the Crash Celeste easter egg).