# Vis3 for React Native

Put the Kavimo Vis3 video player in a React Native or Expo app with a single component.

- React Native (CLI) and Expo
- Runs the player in a `WebView` (`react-native-webview`)
- Plays signed, one-time links from the Kavimo API
- Cleans up after itself: when the component unmounts, the player is removed


## Installation

### React Native (CLI)

```bash
npm install @kavimo-tehran/vis3-react-native react-native-webview
cd ios && pod install
```

### Expo

```bash
npx expo install react-native-webview
npm install @kavimo-tehran/vis3-react-native
```

> In an Expo project, install `react-native-webview` with `npx expo install`, not `npm install`, so you get the version that matches your Expo SDK.


## Quick start

```jsx
import { Vis3 } from '@kavimo-tehran/vis3-react-native'

export default function App() {
  return <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" />
}
```

- `domainName` is your Kavimo stream domain, without `https://`
- `ID` is the ID of the video

To play a signed, one-time link from the API instead, see [One-time link from the API](#one-time-link-from-the-api).

The player fills the width of its parent with a 16:9 shape. To make it narrower, wrap it in a `View` with the width you want.


## Examples

### Inside a screen

```jsx
import { SafeAreaView, Text } from 'react-native'
import { Vis3 } from '@kavimo-tehran/vis3-react-native'

export default function LessonScreen() {
  return (
    <SafeAreaView>
      <Text>Lesson 1</Text>
      <Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" />
    </SafeAreaView>
  )
}
```

### Control the player with your own buttons

Keep `media.api` from `onLoad`, then call it whenever you need:

```jsx
import { useRef } from 'react'
import { View, Button } from 'react-native'
import { Vis3 } from '@kavimo-tehran/vis3-react-native'

export default function Player() {
  const player = useRef(null)

  return (
    <View>
      <Vis3
        domainName="stream.domain.com"
        ID="xxxxxxxxxxxx"
        onLoad={(media) => { player.current = media.api }}
      />

      <Button title="Play" onPress={() => player.current?.actions.Play()} />
      <Button title="Pause" onPress={() => player.current?.actions.Pause()} />
      <Button title="Jump to 1:00" onPress={() => player.current?.actions.Seek(60)} />
    </View>
  )
}
```

### Read information

The player runs inside a WebView, so every `get` method returns a **Promise**. Use `await` (or `.then`):

```jsx
const handleLoad = async (media) => {
  const title = await media.api.get.Title()
  const duration = await media.api.get.Duration()
  console.log(`${title} is ${duration} seconds long`)
}
```

### Listen to playback events

```jsx
const handleLoad = (media) => {
  const api = media.api

  api.events.OnPlay(() => console.log('Playing'))
  api.events.OnPause(() => console.log('Paused'))
  api.events.OnEnded(() => console.log('Finished'))

  api.events.OnTimeupdate(async () => {
    console.log('Now at second', await api.get.CurrentTime())
  })
}

<Vis3 domainName="stream.domain.com" ID="xxxxxxxxxxxx" onLoad={handleLoad} />
```

Each event keeps one function: calling `OnPlay` again replaces the previous one.

### Save the viewer's progress

```jsx
const handleLoad = (media) => {
  const api = media.api

  api.events.OnEnded(async () => {
    await fetch('https://your-api.com/progress', {
      method: 'POST',
      body: JSON.stringify({ video: await api.get.ID(), done: true }),
    })
  })
}
```

### Show another video

Just change `ID`. The player reloads with the new video:

```jsx
import { useState } from 'react'
import { View, Button } from 'react-native'
import { Vis3 } from '@kavimo-tehran/vis3-react-native'

export default function Course() {
  const [videoID, setVideoID] = useState('xxxxxxxxxxxx')

  return (
    <View>
      <Vis3 domainName="stream.domain.com" ID={videoID} />
      <Button title="Next lesson" onPress={() => setVideoID('yyyyyyyyyyyy')} />
    </View>
  )
}
```

### One-time link from the API

Instead of `domainName` and `ID`, give `url` a signed embed link from the Kavimo API: `POST /medias/secure-embeds` (or `/lives/secure-embeds` for a live) returns it in `result.embeds.script.src`. By default it works only once, so a copied link plays nothing. When `url` is set, `domainName` and `ID` are ignored.

Ask for the link on your server, since the request carries your API token, which must never be in the app:

```js
// On your server (Express here, with app.use(express.json()); any backend works the same way)
app.post('/embed-link', async (req, res) => {
  const { id } = req.body
  // Check here that the signed-in viewer may watch this video

  const response = await fetch(`https://${process.env.KAVIMO_API_DOMAIN}/medias/secure-embeds`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.KAVIMO_API_TOKEN}`,
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({ id }),
  })
  const data = await response.json()

  res.json({ url: data.result.embeds.script.src })
})
```

Then fetch a new link each time the player is shown, and pass it to `url`:

```jsx
import { useEffect, useState } from 'react'
import { Vis3 } from '@kavimo-tehran/vis3-react-native'

export default function SecurePlayer({ videoID }) {
  const [url, setUrl] = useState(null)

  useEffect(() => {
    let ignore = false
    fetch('https://your-api.com/embed-link', {
      method: 'POST',
      // add the header that tells your server who is signed in
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ id: videoID }),
    })
      .then((res) => res.json())
      .then((data) => { if (!ignore) setUrl(data.url) })
    return () => { ignore = true }
  }, [videoID])

  if (!url) return null
  return <Vis3 url={url} />
}
```

A one-time link builds the player once. The player is built when `<Vis3 />` mounts, and again whenever `url` changes, and each build needs a link that has not been used yet:

- Fetch the link in the component that shows the player, as above, so that every mount gets its own. Don't keep it in a store, a cache or storage: the next mount would get a used link.
- The link also expires (24 hours by default, set with `--expire-time-link`), so ask for it just before showing the player.

### Watermark (DRM text)

Show the viewer's details over the video, so a screen recording can be traced back. There are two ways.

**In the address (recommended).** Add `drmtext_options` to the link on your server, where you know who the viewer is. The watermark is set before the player loads, and no JavaScript is needed. The value is the options as JSON, encoded in base64, then URL-encoded. In the route of [One-time link from the API](#one-time-link-from-the-api), replace the last line with:

```js
  // The viewer comes from your session, never from the request body
  const viewer = await getViewer(req) // your own code

  const options = {
    text: [viewer.email, viewer.phone],
    time: 4,
    color: '#FFFFFF',
    fontSize: '15px',
    opacity: 0.4,
  }
  const drmtext = encodeURIComponent(Buffer.from(JSON.stringify(options)).toString('base64'))

  res.json({ url: `${data.result.embeds.script.src}?drmtext_options=${drmtext}` })
```

The component stays `<Vis3 url={url} />`, and adds its own parameters after `drmtext_options`.

- `Buffer` encodes the text as UTF-8, so a watermark in any language, Persian too, shows correctly. Don't use `btoa()` on its own: it fails on non-Latin text.
- When the address has `drmtext_options`, `api.DRMText()` is ignored.
- This works without a signed link too: `url` can be the plain embed address, e.g. `https://stream.domain.com/xxxxxxxxxxxx/embed?drmtext_options=...`.

**With the player API.** Call `api.DRMText()` in `onLoad`, before playback starts:

```jsx
const handleLoad = (media) => {
  media.api.DRMText({
    text: ['user@example.com', '09123456789'],
    time: '2.5',        // seconds between moves (optional)
    color: '#FFFFFF',   // (optional)
    fontSize: '13px',   // px or % (optional)
    fontStyle: 'bold',  // normal, bold or italic (optional)
    fontName: 'arial',  // (optional)
    opacity: '0.4',     // (optional)
  })
}
```

### TypeScript

Types are included:

```tsx
import { Vis3, Vis3Media } from '@kavimo-tehran/vis3-react-native'

const handleLoad = (media: Vis3Media) => {
  media.api.actions.Play()
}
```


## Props

| Prop         | Type     | Required     | Description                                              |
| ------------ | -------- | ------------ | -------------------------------------------------------- |
| `domainName` | string   | Unless `url` | Your stream domain, e.g. `stream.domain.com`             |
| `ID`         | string   | Unless `url` | The video ID. Change it to show another video            |
| `url`        | string   | No           | An embed address to load instead of the one built from `domainName` and `ID`, usually a signed link from the API (`script.src`). It may carry its own parameters, such as `drmtext_options`. See [One-time link from the API](#one-time-link-from-the-api) |
| `onLoad`     | function | No           | Called once the player is ready, with the `media` object |


## The `media` object

`onLoad` receives `media`. Everything you can do with the player is on `media.api`.

### `api.get`: read information (returns a Promise)

| Method              | Resolves to                  |
| ------------------- | ---------------------------- |
| `get.ID()`          | The video ID                 |
| `get.Title()`       | The video title              |
| `get.Duration()`    | Length, in seconds           |
| `get.CurrentTime()` | Current position, in seconds |

### `api.actions`: control playback

| Method                     | Does                                           |
| -------------------------- | ---------------------------------------------- |
| `actions.Play()`           | Plays                                          |
| `actions.Pause()`          | Pauses                                         |
| `actions.Seek(seconds)`    | Jumps to a position                            |
| `actions.Forward(seconds)` | Goes forward by the given seconds              |
| `actions.Rewind()`         | Goes back 5 seconds                            |
| `actions.Destroy()`        | Removes the player and stops all its downloads |

You don't need `Destroy()` with `<Vis3 />`: unmounting the component already does it. It is for a player you keep on screen but no longer want running.

### `api.events`: listen to playback

| Method                    | Your function runs when…                       |
| ------------------------- | ---------------------------------------------- |
| `events.OnPlay(fn)`       | Playback starts or resumes                     |
| `events.OnPause(fn)`      | Playback pauses                                |
| `events.OnEnded(fn)`      | The video reaches the end                      |
| `events.OnTimeupdate(fn)` | The position changes; read `get.CurrentTime()` |

### `api.DRMText(options)`: watermark

| Option      | Example                | Description                      |
| ----------- | ---------------------- | -------------------------------- |
| `text`      | `['user@example.com']` | Lines of text to show (required) |
| `time`      | `'2.5'`                | Seconds between moves            |
| `color`     | `'#FFFFFF'`            | Text color                       |
| `fontSize`  | `'13px'`               | Size in px or %                  |
| `fontStyle` | `'bold'`               | `normal`, `bold` or `italic`     |
| `fontName`  | `'arial'`              | Font family                      |
| `opacity`   | `'0.4'`                | From `0` to `1`                  |


## Troubleshooting

| Problem                                  | Fix                                                              |
| ---------------------------------------- | ---------------------------------------------------------------- |
| Nothing shows up                         | Check `domainName` (no `https://`, no trailing `/`) and `ID`     |
| Nothing shows up with `url`              | The link was used already or has expired: get a new one for each build of the player. Pass `script.src`, not `script.tag` |
| Error about `react-native-webview`       | Install it (see *Installation*); on iOS run `pod install`        |
| `get.Title()` prints `[object Promise]`  | `get` methods return Promises: use `await`                       |
| `Forward()` does nothing                 | Pass the seconds: `Forward(10)`                                  |


## License

MIT
