# Web

Use this reference to integrate the public Web SDK in a browser or a client-side React component.

## Verified baseline

<!-- BEGIN GENERATED:version-web-baseline -->
Last verified 26 November 2026:

- Public npm package: `@nosmai/web-sdk@1.0.0`
- Build tools: Node.js 18 or later, subject to your bundler’s minimum
- Browser runtime: camera access, WebGL2, WebAssembly SIMD and Web Crypto on HTTPS or localhost
<!-- END GENERATED:version-web-baseline -->

## Install

<!-- BEGIN GENERATED:version-web-install -->
Install the public package and commit the resulting lockfile.

```sh
npm install @nosmai/web-sdk@1.0.0
```

Copy `engine/`, `engine-baseline/` and `models/` from this same package into a publicly served directory. Pass its URL as `assetBase`. The [Web installation guide](https://nosmai.com/docs/effects/installation/web/) includes a build-time copy script.
<!-- END GENERATED:version-web-install -->

## Start and release a preview

Mount the canvas first. Call the following from a camera start action, using the licence key registered for the site’s origin. Configure the SDK once for the session. Attaching the canvas starts licence verification. Observe `licenseStatusChanged` for its outcome.

```ts
import { Nosmai } from '@nosmai/web-sdk'

export async function startPreview(canvas: HTMLCanvasElement, licenseKey: string) {
  const result = await Nosmai.initialize(licenseKey, { assetBase: '/nosmai' })
  if (!result.ok) throw result.error ?? new Error('Nosmai initialization failed')

  const sdk = Nosmai.instance
  try {
    await sdk.attach(canvas)
    await sdk.camera.start({ position: 'front' })
    return sdk
  } catch (error) {
    sdk.dispose()
    throw error
  }
}
```

Use `sdk.camera.stop()` to stop capture while keeping the runtime attached for a restart. Call `sdk.dispose()` when the component permanently releases the session. For a later session, initialize and attach again. The [Web quickstart](https://nosmai.com/docs/effects/quickstart/web/) shows the complete lifecycle.

## Apply and clear effects

For a local package, pass the selected `File` to `sdk.effects.apply(file)`. For a Cloud Filter, use the ID returned by the catalog. A download returns bytes on Web. Run these handlers after starting the preview.

```ts
import { Nosmai } from '@nosmai/web-sdk'

export async function applyCloudEffect(effectId: string) {
  const sdk = Nosmai.instance
  const bytes = await sdk.cloud.download(effectId)
  await sdk.effects.apply(bytes)
}

export async function clearEffect() {
  await Nosmai.instance.effects.clear()
}
```

For beauty controls, capture and recording, check the capability and signature in the installed package and [Web API reference](https://nosmai.com/docs/effects/reference/api/web/). Keep the host’s canvas or media track ownership explicit when integrating a streaming provider.

## Verify a deployment

- Serve the app over HTTPS or localhost. For embedded previews, allow camera access in the iframe and the page’s Permissions Policy.
- If attaching fails, check that the deployed asset URLs serve JavaScript, WASM and model files. A single-page app can return its HTML fallback with a successful HTTP status.
- If the licence fails, check the registered origin and licence state. Then test camera permission denial, switching effects, stopping capture and reopening the preview on the target browser.
- If serving runtime assets across origins, check CORS, Content Security Policy and the WASM MIME type. [Web installation](https://nosmai.com/docs/effects/installation/web/)

In the npm release above, `dist/recorder.d.ts` imports `./canvas-mirror.js` without a matching declaration. A strict TypeScript build may report TS7016 there. If that error blocks validation, `skipLibCheck: true` skips dependency declaration checks while preserving type checks on application calls to Nosmai.
