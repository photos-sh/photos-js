# Changelog

All notable changes to this library are written down here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the library
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 1.5.0 (2026-11-30)

- `select` takes `single`, which treats everything selected as one object: the
  faint line the model can leave where two objects meet (a bottle in front of
  its gift box), and gaps narrower than about 12 pixels on a 2000 pixel photo,
  are closed, and the inside is made opaque. It also takes the edge controls
  of `removeBackground`: `smooth` (0 to 10), `shift` (-10 to 10 pixels) and
  `hardness` (0 to 100). Each is sent only when set. A `select` job takes them
  in `params`. Needs the API of 30 November 2026; an older one answers `400`
  (`BadRequestError`, "unknown parameter").

## 1.4.0 (2026-11-23)

- `removeBackground` takes six options for the cutout's edge: `feather` (0 to
  10 pixels: how soft the edge is, `0` for the model's hard edge; left out,
  it grows with the photo), `smooth` (0 to 10: irons out ripples in the
  outline), `shift` (-10 to 10 pixels: moves the edge, inward when negative,
  which trims the light rim a dark subject shows on a dark background),
  `hardness` (0 to 100: narrows the edge after the feather), `decontaminate`
  (`false` keeps the photo's own colours in the soft edge; the API's default
  is `true`) and `solidify` (makes semi-transparent areas inside the subject
  opaque). Each is sent only when set, and `feather: 0` and
  `decontaminate: false` are sent. The API checks the ranges and answers a
  value outside one with `400` (`BadRequestError`). A `remove-background` job
  takes them in `params`. Needs engine 0.1.16 (`feather` alone, 0.1.13).

## 1.3.0 (2026-11-20)

- `removeBackground` takes `model`, the model that finds the subject: `atlas`
  (the API's default) for everyday product photos, `lumen` for pale packaging
  on a light backdrop and close-ups where the product fills the photo, `muse`
  for people. Each costs the same. It is typed `BackgroundModel` (exported),
  the three names or any other string, so a model the API adds later works
  without a new release; it is sent only when set, and works with `studio`. A
  `remove-background` job takes it in `params`. Needs engine 0.1.14.

## 1.2.0 (2026-11-16)

- `run` recipes can read the photo with `[barcodes]` (`all_formats = true`
  for every format) and `[text]`. The image result has what they found:
  `barcodes` (`Barcode[]`, from `X-Barcodes`), `textLines` (`string[]`, the
  lines top to bottom, from `X-Text`) and `textTruncated` (`X-Text-Truncated`:
  lines were left out to keep the header under 8 KB). `barcodes` and
  `textLines` are `null` when the recipe has no such step, or when the header
  is not the JSON expected, and `[]` when the step found nothing. They are on
  every `ImageResult`, so a job item's `image()` has them too. The field is
  `textLines`, not `text`, because `VectorizeResult` has a `text()` method.
  Reading steps need an engine with them (Vallic/photos#7); an older engine
  answers `422` (`UnprocessableError`).
- `preset(name)` returns a built-in preset's recipe as TOML
  (`GET /v1/presets/{name}`); an unknown name is a `NotFoundError`.

## 1.1.0 (2026-11-16)

- `removeBackground` takes `studio`, for studio shots (a product on a plain,
  light backdrop): it also keeps what clearly stands out from the backdrop and
  touches the product, such as the gift box, case or lid shown with a bottle.
  It is sent only when given.
- `subjectFound` docs: since engine 0.1.9 the API returns the photo as it was,
  with `X-Subject-Found: false`, whenever no subject is found (under 3% of the
  photo), not only for an empty canvas.

## 1.0.0 (2026-11-13)

First version.

- `identify` matches against the organisation's own catalogues (uploaded in
  the console; turned on per organisation). Without it the API answers
  `404 not_found` (`NotFoundError`). A catalogue is one of seven kinds of
  product, and the evidence and the label's values follow it: `sku`, `brand`,
  `quantity`, `pack`, `spf`, `strength`, `count`, `spec`, `model` beside the
  wine and spirits ones.
- `Photos` client: API key and base URL from arguments or the environment
  (`PHOTOS_API_KEY`, `PHOTOS_BASE_URL`), a 120 s timeout, two retries on a busy
  `503` (honouring `Retry-After`) and on failed connections, an injectable `fetch`,
  and an `AbortSignal` on every method.
- Edit: `removeBackground`, `resize`, `upscale`, `erase`, `removeText`, `run`.
- Editing tools: `enhance`, `crop`, `watermark` (text, or a logo sent as a
  `watermark` part), `expand`, `vectorize` (an SVG, with `paths` and `text()`),
  `blurFaces`, `idPhoto` and `idPhotos`, `denoise`, `colorize`, `select`
  (`points` and `exclude` repeat as `point` and `exclude`), `restoreFaces`.
- `removeBackground` stages the cutout: `width`, `height`, `fill`, `align`,
  `shadow`, `reflection`, `blur`, and `backgroundImage` (sent as a
  `background` part). `resize` takes `trim`, `trimTolerance` and `dpi`.
- Results carry what the API says in headers: `subjectFound` on
  `removeBackground` and `crop` (`undefined` when the API does not say),
  `faces` on `blurFaces`, `passed`, `findings` and `headMm` on `idPhoto`,
  `score` on `select`, `faces` and `facesSkipped` on `restoreFaces`.
- Check and fix: `check`, `fix`, `marketplaces`.
- Read: `readBarcodes`, `readText`, `readLabel`, `identify`, `palette`,
  `findFaces`, `caption`.
- Account: `account`, `presets`, `health`, `webhookSecret`.
- Batch jobs: `jobs.create`, `jobs.get`, `jobs.list`, `jobs.delete`,
  `jobs.result`, `jobs.wait`. A job item result has `image()`, `json()`,
  `text()`, and for `remove-text` and `fix` jobs `removeText()` and `fix()`
  with the counts and the verdict.
- Batch jobs take the operations `enhance`, `crop`, `palette`, `watermark`,
  `expand`, `vectorize`, `faces`, `blur-faces`, `id-photo`, `denoise`,
  `colorize`, `select`, `restore-faces` and `caption`. A job item result has
  `removeBackground()`, `crop()`, `vectorize()`, `blurFaces()`, `idPhoto()`,
  `select()` and `restoreFaces()` for the results of those jobs. A `select`
  job takes `points`, `exclude` and `box` as the method does.
- Webhooks: `verifyWebhook` (also `Photos.verifyWebhook`), on Web Crypto.
- Errors: `PhotosError`, `ApiError` and a subclass per API error code,
  `ConnectionError`, `TimeoutError`, `WebhookError`.
