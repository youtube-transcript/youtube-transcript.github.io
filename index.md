# YouTube Transcript API and SDKs

Get the transcript of any YouTube video, playlist or channel from your own code. The [YouTube Transcript API](https://youtubetranscript.net/api) is a REST API with API keys, JSON, TXT, SRT and VTT output, and an OpenAPI 3.1 description. These pages collect the official SDKs and the shortest path to a first transcript.

## Quick start

1. Sign in at [YouTubeTranscript.net](https://youtubetranscript.net/) and create an API key on the API keys page of your account.
2. Put it in `YTT_API_KEY`.
3. Request a transcript.

```bash
export YTT_API_KEY="ytt_..."

curl https://api.youtubetranscript.net/v1/transcript \
  -H "Authorization: Bearer $YTT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.youtube.com/watch?v=jNQXAC9IVRw", "waitMs": 10000}'
```

A ready transcript returns `200` with `segments`, each with `text`, `start` and `duration`. Longer work returns `202` with a `jobId`; poll `GET /v1/transcript/job/{jobId}` until it finishes. The SDKs poll for you.

## Official SDKs

Every SDK reads `YTT_API_KEY`, waits for long jobs, retries safely with an `Idempotency-Key`, and raises one error type that carries the error code.

| Language | Install | Source |
| --- | --- | --- |
| Python | `pip install youtubetranscript-net` | [youtubetranscript-python](https://github.com/youtube-transcript/youtubetranscript-python) |
| JavaScript / TypeScript | `npm install youtubetranscript-net` | [youtubetranscript-js](https://github.com/youtube-transcript/youtubetranscript-js) |
| Go | `go get github.com/youtube-transcript/youtubetranscript-go` | [youtubetranscript-go](https://github.com/youtube-transcript/youtubetranscript-go) |
| Rust | `cargo add youtubetranscript-net` | [youtubetranscript-rust](https://github.com/youtube-transcript/youtubetranscript-rust) |
| Ruby | `gem install youtubetranscript-net` | [youtubetranscript-ruby](https://github.com/youtube-transcript/youtubetranscript-ruby) |
| PHP | `composer require youtubetranscript-net/youtubetranscript-net` | [youtubetranscript-php](https://github.com/youtube-transcript/youtubetranscript-php) |
| Java | `implementation("net.youtubetranscript:youtubetranscript-net:0.1.1")` | [youtubetranscript-java](https://github.com/youtube-transcript/youtubetranscript-java) |
| C# / .NET | `dotnet add package youtubetranscript-net` | [youtubetranscript-dotnet](https://github.com/youtube-transcript/youtubetranscript-dotnet) |
| Elixir | `{:youtubetranscript_net, "~> 0.1"}` | [youtubetranscript-elixir](https://github.com/youtube-transcript/youtubetranscript-elixir) |

```python
from youtubetranscript_net import YouTubeTranscript

client = YouTubeTranscript()  # reads YTT_API_KEY
result = client.transcripts.get("https://youtu.be/jNQXAC9IVRw")

for segment in result.transcript.segments:
    print(segment.start, segment.text)
```

## Languages and videos without captions

`language` is a comma-separated priority list: `en` for English captions, `pt-BR,pt` for Brazilian then any Portuguese, `auto` for the video's own captions, and `asr` for speech-to-text when there are no captions. `GET /v1/transcript/info` lists a video's caption languages for free.

## Playlists and channels

`POST /v1/batch` takes a list of links, a playlist or a channel. When the batch completes, `GET /v1/batch/{batchId}/export` returns a ZIP of TXT, SRT, VTT or JSON files, or one CSV. Batches open once the account has bought a credit pack. The same batches run in the browser on the [bulk transcripts page](https://youtubetranscript.net/bulk).

Channel IDs are the stable way to store a channel. The free [Channel ID Finder](https://youtubetranscript.net/youtube-channel-id-finder) turns a link or @handle into the `UC…` channel ID and the uploads playlist ID.

## Credits and limits

The API spends the same credits as the website: 1 credit per started 5 minutes of video. Every account gets 3 free credits a day, and packs start at 200 credits for $10 on the [pricing page](https://youtubetranscript.net/pricing). A video in your library costs nothing, and a failed video is not charged. Each key gets 60 requests a minute.

## See it before you code

The free [Chrome extension](https://chromewebstore.google.com/detail/youtube-transcript/oegenacmchmplkfhmeodchfpcffcjpdf) shows a video's transcript and caption tracks beside the player, a quick way to check what the API will return. The [2-minute demo](https://www.youtube.com/watch?v=tww0z0RJce8) shows the panel.

The SDKs are reference clients for the REST API. When the docs and an SDK differ, the [API documentation](https://youtubetranscript.net/api) is the source of truth.
