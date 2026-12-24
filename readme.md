# Leap JavaScript SDK (retired)

This package used an earlier Leap API. For a new app, use [the current API quickstart](https://www.tryleap.ai/docs/quickstart?utm_source=github&utm_medium=referral&utm_campaign=leap_examples&utm_content=legacy_sdk) or [start with a working JavaScript app](https://github.com/leap-ai/flux-image-studio). Keep API keys on your server.

## Find public models

This command works without an API key. It lists the current model IDs and prices.

```sh
curl -fsS https://api.tryleap.ai/v1/public/models \
  | jq '.data[] | {id, pricing}'
```

Read the input fields for a specific model before you submit a request. For example, [FLUX.2 Pro](https://api.tryleap.ai/v1/public/models/black-forest-labs/flux-2-pro) accepts a prompt and an optional seed.

## Move from training to a reference photo

The current API has no equivalent of the old `getTrainingJob` method. A historical training ID cannot be used as a generation ID. [Avatars](https://github.com/leap-ai/leap-ai-avatars) shows how to use a single reference photo for an avatar or headshot without training a model.

## Wait for audio and other results

For a new [audio request](https://www.tryleap.ai/docs/examples/speech-and-music), save the ID from `POST /v1/generations`. A queued or running job may have no output yet. Read `GET /v1/generations/{id}` at the interval in `Retry-After`. When the status is `succeeded`, save the file from `output[0].url`. Stop on `failed` or `canceled`.

The [status and recovery guide](https://www.tryleap.ai/docs/generations) explains the current response format. [Contact support](https://www.tryleap.ai/docs/support) for historical runs. Keep keys, signed URLs and personal files out of public issues.

## Maintaining an existing installation

The [previous README](https://github.com/leap-ai/leap-sdk-deprecated/blob/ffd6c4ec22235be5d8a4c834df3271ae144c65a8/readme.md) is available for historical reference. Do not enter a current key into the old application. The original source, package metadata and history remain available.
