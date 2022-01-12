The most difficult part of running Celeste is setting up the infrastructure to support the bot. Celeste's design is significantly different from other Twitch bots. Because she's not a "web app," there are some steps involved in authorizing the application and establishing communication with Twitch.

## Registering the Bot With Twitch

Because Celeste runs locally on the user's computer, the user will need to have their own developer account registered on dev.twitch.tv and obtain their own client ID and secret. _Do not share your client secret!_

## Setting Up a Web Server for Receiving Events

Celeste requires a web server between her and Twitch to receive events from Twitch such as raids, redemptions, and subscriptions. For security reasons, Celeste does not contain a web server of her own, so the user will need to install one.

### Obtaining an SSL Certificate

Twitch's EventSub API requires SSL (https://). This means the callback URL the user configures and points to their web server will need to have a valid SSL certificate. 