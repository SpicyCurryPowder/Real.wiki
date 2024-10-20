# Features
- location-based tracking for where news are reported (takes in the user's current location when posting or interacting with the news article.)
- designated 'Source' page for each post so that users can append reliable sources and vote on sources they agree with
- consolidated 'Verified News' page for all news verified by our content moderators
- Homepage displays all recent unverified news that has gained more attention as of recently and requires more detail (requires more sources, more feedback, lacking confidence in validity of post)

# Functionalities
- 'Map' tab displays a map view relative to the user's current location and charts out news in a 10km radius to the user
- Users can view these nearby posts and quickly navigate to these posts to verify them, if they wish.
- News post creation: users can report on live news and choose to upload a photo to capture the incident. As soon as the post is created, people in the vicinity will receive notification of this news report. This is how we ensure that while news are "coming in hot", people can react aptly and be quick to verify/debunk the news.

# API used
**Leaflet:** an open-source Javascript library for mobile-friendly interactive maps. Allows for marker cluster capabilities, retrieve user’s current location and pin point exact locations of news sources

* An open-source JavaScript library
Link : https://leafletjs.com/

**NewsData.IO:** an open-source live-news API that provides live news and headlines from global news sources as soon as they are published online. This resource allows us to track and analyze large volumes of data related to our project.

* The specific targeted API used in this project: https://newsdata.io/api/1/news?apikey=pub_56075f99b6e00ecfe77bc6ce29b227bcdcac7&q=australia&country=au&language=en

