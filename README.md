# Screenshot Twitter / X examples

These images show the same [public post by @jack](https://x.com/jack/status/20) with three sets of display options. The counts reflect the time of capture.

Use the JSON examples below with `POST /screenshot` on [RapidAPI](https://rapidapi.com/eiconstela/api/screenshot-twitter-x) or [JoJ API](https://jojapi.com/hub/api/screenshot-twitter-x). Each marketplace provides its own host and authentication headers.

## Light with engagement counts

![Light screenshot of the post with its timestamp and engagement counts](light.png)

```json
{
  "url": "https://x.com/jack/status/20",
  "light_mode": "light",
  "padding": [
    100,
    100,
    100,
    100
  ],
  "format": "bytes"
}
```

## Dim with the counts hidden

![Dim screenshot showing the post and timestamp without engagement counts](dim.png)

```json
{
  "url": "https://x.com/jack/status/20",
  "light_mode": "dim",
  "padding": 100,
  "show_views": false,
  "show_reply": false,
  "show_like": false,
  "show_retweet": false,
  "show_bookmark": false,
  "format": "bytes"
}
```

## Dark from a Base64 response

![Dark screenshot of the post with the engagement row visible](dark.png)

This PNG was decoded from the data URI in `data.base64`.

```json
{
  "url": "https://x.com/jack/status/20",
  "light_mode": "dark",
  "padding": 100,
  "format": "base64"
}
```
