# HairFit AI AR

Responsive, private browser-based hairstyle fitting room built with TypeScript, Vite, MediaPipe Face Landmarker and Three.js. No paid API, account, backend, or image upload is required.

## Run

Use Node.js 22.12+ (or 20.19+):

```sh
npm ci
npm run dev
npm run build
npm run preview
npm test
npx playwright test
```

Browser checks use installed Google Chrome; install it or change `channel` in playwright.config.ts. Vite serves localhost on port 5173. Deploy the generated `dist/` folder to any static host (Vercel: build `npm run build`, output `dist`; Netlify: same). Camera access requires HTTPS outside localhost. No deployment has been created automatically.

## Features

- Front-facing webcam, one-face MediaPipe tracking and smoothed 3D head orientation.
- Five original procedural hairstyles: modern quiff, textured fringe, middle part, slick back and buzz cut.
- Six colors, overall size, width, vertical position and depth controls.
- Approximate face shape suggestions based on frontal landmark proportions.
- Mirrored PNG capture compositing the original camera frame with the transparent 3D overlay.
- Camera-free rotating 3D preview, responsive desktop/mobile layout, accessible labeled controls.
- Explicit start/stop, camera permission feedback, face-loss hiding, automatic camera stop when the page becomes hidden.

## How tracking works

Face Landmarker runs in VIDEO mode, at most about 22 detection calls per second. Three.js renders separately on animation frames. A canonical face transformation matrix supplies rotation; normalized brow and temple landmarks supply screen placement and scale. Video and canvas share the exact same aspect ratio and mirrored container. Photo capture applies the same mirroring to both layers. Fit is approximate, smoothed and manually adjustable; this is not a calibrated physical head scan. Recommendations update only when the head is reasonably frontal.

References: [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker/web_js), [Three.js](https://threejs.org/docs/).

## Honest limitations

**Included hair is stylized procedural geometry, not realistic GLB assets.** Spheres and tufts provide an interactive technical preview. They do not reproduce individual strands, salon fades, natural hairlines, scalp shading or exact haircut outcomes. No realistic hair assets are bundled or implied.

The webcam image remains untouched. Existing hair is neither segmented nor removed, so long hair can remain visible outside the overlay. There is no face mesh depth occlusion, so extreme head turns or virtual fringe can overlap the face. Glasses, hats, low light, fast movement, profile views and different head proportions reduce fit quality. A buzz cut cannot make existing long hair disappear. This is an AR overlay, not generative photo editing or VR.

Face shape classification uses heuristic ratios, not a trained face shape classifier or beauty score. It can be inaccurate and fluctuates with angle and perspective. Personal taste matters more than the suggestion.

Detection runs synchronously on the main thread; lower-end phones may stutter or heat up. Future production work should move inference into a worker, add real-device performance budgets and calibrated depth occlusion. Browser/WebGL/camera support varies, particularly in embedded browsers. Use current Chrome, Safari or Edge and test on target devices.

For photorealistic upgrades, add independently licensed, groomed GLB/GLTF hair assets with a consistent head coordinate origin and scale, asset-specific fit metadata, transparent hair-card material handling and a depth-only occlusion mesh. Existing hair replacement additionally needs segmentation and background reconstruction; a GLB alone does not solve it. Preserve creator attribution and redistribution rights for every added asset.

## Privacy and external downloads

Camera frames, landmarks and captured photos are processed locally; the app has no analytics or upload endpoint. The browser downloads MediaPipe WASM from jsDelivr and Google's face landmark model on first use, plus Google Fonts. These providers receive normal network request metadata. Internet is needed on first load; this is not an offline app. Self-host the model, WASM and fonts for an offline or stricter privacy deployment. Stopping the session releases camera tracks. Captures download only when requested.

## Validation

`npm test` checks the geometric classifier, including degenerate inputs and all five shape branches. Playwright covers style/color/fit controls, reset, WebGL preview, desktop/mobile layout camera-denied recovery, synthetic camera startup and camera-track release. A real person must still validate camera alignment, pose signs, occlusion, photo appearance and performance on desktop, Android Chrome and iOS Safari. Automated interface tests are not proof of photorealistic fitting.

## Licenses

App code: MIT (see LICENSE). Three.js: MIT. MediaPipe: Apache-2.0; check model distribution terms and model cards before redistribution. Dependencies retain their own notices. The app references Google's hosted model rather than redistributing it. No third-party hair artwork or models are included.
