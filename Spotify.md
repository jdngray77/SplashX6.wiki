## Spotify Integration for Splash X6.

If you get bored of the internal soundtrack, Splash let's you play your own music instead, and control it from within the game!

*Note that the game cannot stream from Spotify, but it can control a Spotify client you have open elsewhere.*

# Connecting Splash X6 to your Spotify account.

> N.B : Whilst in development mode, ***this can only be completed by whitelisted developers & testers.***

### 1 : In X6, navigate to `preferences > sound` and click `Connect to Spotify`.

![Screen Shot 2021-06-29 at 10 54 04 am](https://user-images.githubusercontent.com/50697488/123777891-86b50080-d8c8-11eb-8f8e-d51493cfe98a.png)

This button will
- Exit fullscreen (F11 to toggle back in)
- Send a request to Spotify to connect.
- Open a web page in your default browser.

### 2 : In the web page, log in to Spotify and click 'agree'. 

![Screen Shot 2021-06-29 at 10 55 52 am](https://user-images.githubusercontent.com/50697488/123778146-b82dcc00-d8c8-11eb-8a55-349cbde22947.png)

You'll be shown an authentication code provided by Spotify. 

![Screen Shot 2021-06-29 at 10 56 14 am](https://user-images.githubusercontent.com/50697488/123778153-b9f78f80-d8c8-11eb-9842-f86646742e1f.png)


### 3 : Copy this code, and paste it into the box in `preferences > sound`

![Screen Shot 2021-06-29 at 10 56 33 am](https://user-images.githubusercontent.com/50697488/123778417-fb883a80-d8c8-11eb-960c-0c72c49c4b50.png)

### 4 : Click 'Authenticate'.

X6 will take a few seconds to talk to Spotify.

- It will use this code to connect to the api.
- API requests will be built and cached
- Information about your playlists, albums and artists will be cached
- Information about your current playback will be cached
- If connection is successful, the Spotify window will be added in-game.

# The GUI

> N.B. : This window is not available in-game if X6 cannot connect to Spotify.

![Screen Shot 2021-06-29 at 10 52 03 am](https://user-images.githubusercontent.com/50697488/123777394-1312f380-d8c8-11eb-9c4a-b236d60f95c7.png)

The Spotify window displays the album art of the track that is currently playing.

When open, it updates with Spotify's api every 5 seconds.

Directly below are controls for pause/play, next, previous and volume. When you play/pause Spotify from within X6, the game will inversely stop/start the playback of the soundtrack, so the two don't overlap. It may take a few seconds for this to happen.

At the bottom of the window you can choose what Spotify context you would like to listen to (Playlist, Album or Artist). 

To do so:
- Select the type of context you would like to play (Playlist, Album or Artist) using the topmost dropdown box.
- Use the second box to select which you would like to play. It will show up to the first 50 of the current context.

Once you select a context, it will automatically begin playing.

# Removing

If you'd like to revoke X6's access to your account, follow [Spotify's instructions](https://support.spotify.com/us/article/spotify-on-other-apps/) to log into your account, and remove `Splash X6`.

# Troubleshooting

You may encounter a message indicating that X6 could not identify an active Spotify client.

![Screen Shot 2021-06-29 at 10 50 09 am](https://user-images.githubusercontent.com/50697488/123777172-d515cf80-d8c7-11eb-92d6-2223239665e9.png)

For Spotify to provide information about your playback, you must have a Spotify client open and playing on the device you would like to listen on. 

However, sometimes the API may still not provide information and requires you to re-start Spotify and initiate playback. Once X6 is able to communicate with a client, within five or so seconds it should update and show information about your playback.

# Technical

## [Authorisation Scopes](https://developer.spotify.com/documentation/general/guides/scopes/)

These scopes define what X6 may and may not do with a connected account. The scopes below are found in the Spotify class in the `SCOPE` constant.

When connecting, the user is informed that X6 will have access to everything that these scopes define. They choose to accept or decline.

### Splash X6 requests the following scopes :

#### [user-modify-playback-state](https://developer.spotify.com/documentation/general/guides/scopes/#user-modify-playback-state)

Allows X6 to play/pause, change playback context, skip tracks & change volume. It also permits some un-implemented features such as loop
and shuffle.

#### [user-read-playback-state](https://developer.spotify.com/documentation/general/guides/scopes/#user-read-playback-state)

Allows X6 to read the current state of playback, i.e playing or paused, volume, etc.

#### [user-read-currently-playing](https://developer.spotify.com/documentation/general/guides/scopes/#user-read-currently-playing)

Allows X6 to read the context and track that is currently playing, so that it can be displayed.

#### [user-library-read](https://developer.spotify.com/documentation/general/guides/scopes/#user-library-read)

Allows X6 to read your saved songs, public albums, etc.

#### [playlist-read-private](https://developer.spotify.com/documentation/general/guides/scopes/#playlist-read-private)

Allows X6 to read your privately saved playlists. These are playlists you follow that don't show on your public profile.

#### [playlist-read-collaborative](https://developer.spotify.com/documentation/general/guides/scopes/#playlist-read-collaborative)

Allows X6 to read collaborative playlists that you follow.

#### [user-follow-read](https://developer.spotify.com/documentation/general/guides/scopes/#user-follow-read)

Allows X6 to read what artists you follow.

## Tokens

X6 stores the Authorisation code, API token, and refresh token insecurely in the preferences file.

If the user revokes access, these tokens become useless.

These tokens only allow communications between an X6 client and the given user.

## Secret

The secret ensures that only a X6 client is using those tokens to access your account.

***It is not securely stored***. It's kept in the source like an insecure ameba.