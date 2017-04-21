Though we had originally intended to populate our website dynamically using the Twitch or IGDB APIs, we ultimately found this integration lay outside the scope of the project. Thus, in all phases, _almost_ all of our data was manually curated by the team. We collected information from twitch.tv and igdb.com and rendered that info in an original way. 

# Data Sources
* **[Twitch](https://twitch.tv):** 
  * All streamer information, including text (like name and bio), live streams, and past videos.
  * Live Streamers tables on game pages use API data to dynamically populate. 
  * All other streamer information was manually collected. 
* **[Twitch API documentation](https://dev.twitch.tv/docs/v5/guides/embed-video/):**
  * Code for integrating videos, including live streams and past videos
* **[IGDb (Internet Game Database)](https://www.igdb.com/):**
  * Video game information, including text and images
  * Genre information

# UI
* **HTML:** We used HTML to curate the content of our webpages. This was a new experience for all of us, but in the end we got the hang of it. 
* **CSS:** We used CSS to lay out the content we'd created in HTML. CSS is a styling language that controls a page's layout and the styling of elements.
* **Bootstrap:** Bootstrap is a form of CSS that involves using a vast and publicly-available stylesheet. It's especially good at ensuring a page's layout adjusts by screen size. 
* **Javascript and jQuery:** We used these languages for more complicated functionality than HTML and CSS could provide; for example, our game instance pages have slideshows, which requires the use of Javascript, and the Live Streamers tables on game pages use jQuery. 
* **W3Schools:** This isn't a language or a tool, but it was an important part of our process. [W3Schools is a website](https://www.w3schools.com/) that provided essential tutorials in HTML and CSS. We couldn't have done what we did without it. We also used W3School's CSS stylesheet to supplement our own work. 

# Back-End
* **Flask:** Flask is a Python package that facilitates routing for webpages. When a user clicks a link and the URL changes, a function is called that pulls up a certain page. This is more useful for dynamic websites than static ones like ours, but we had fun messing with it. 

# Hosting
* **[Github](https://github.com/):** Github provided a repository that we filled up with all of our website's files. When you run the website, it bases its content off of what's in the repo.
* **[Digital Ocean](https://www.digitalocean.com/):** This hosting service was more complicated than GitHub Pages, which we had used previously, but setting it up was an eye-opening experience in the complexity of URLs, IP addresses, and DNSs. One of its main advantages, we found, was that we were able to update our GitHub repo however much we wanted, and until we cloned the repo to our Digital Ocean server, the changes wouldn't show up on our publicly-facing website. 
* **[Namecheap](https://nc.me/):** True to its name, this service freely provided us with a domain (www.streamersurf.me) where our website could live. 

# Version Control
* **Git:** We each used Git to pull files from and push files to our repo.

# Collaboration
* **[Slack](https://slack.com/):** This tool allowed us to communicate in what was essentially a team-specific chat room. We used it mainly to schedule meeting times and provide quick updates on our pages' statuses. 