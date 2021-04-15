[brie.fi/ng](?ref=gh&kw=briefing)  •  Written by [Dirk Holtwick](https://holtwick.de?ref=gh&kw=briefing)  •  [@holtwick](https://twitter.com/holtwick)  


_Why starting another video conference tool?_

During the Corona pandemic 2020-2021, I tried to create a peer-to-peer solution for homeschooling called [peer.school](https://peer.school/?referrer=peer.school). Although the project has been retired for various reasons, I learned so much about WebRTC and video/audio communication, that I did want to reuse this knowledge in this project.

_Why is it free and Open Source?_

Only a free project does not require the user to create an account and unveil payment information, that could be used to identify that person. This is why the project is free and will remain free, as long as no additional costs like maintaining TURN servers etc. will require some funding. If you want to support me and the project directly you can [via Github](https://github.com/sponsors/holtwick) or [via PayPal](https://www.paypal.me/apperdeck). If you are interested in sponsoring please, contact me at [briefing@holtwick.de](mailto:briefing@holtwick.de).

_Which servers are actually involved in a call?_

- Briefing website (provides the web app)
- Briefing signaling server (coordinates peers in rooms)
- Briefing STUN/TURN server (helps to traverse fire walls)