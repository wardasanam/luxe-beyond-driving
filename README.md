# LUXE — Beyond Driving
Independent motorsport-inspired portfolio concept. Fictional vehicle specifications, prices, pricing packages and engine audio; not an actual Ferrari product or affiliate site.

## Run
The app is static HTML, vanilla ES modules, Three.js r170, local Draco, GSAP 3.12.5, Lucide 0.468 and Tailwind 3. Serve `dist/` over HTTP (e.g. `python3 -m http.server 8080 --directory dist`) rather than opening the HTML via file://. All runtime libraries, fonts, model and poster are bundled. The 3D experience requires WebGL 2; devices without it receive a clearly identified static overview.

## Revised features
- Automotive opening with a non-blocking loading indicator, real model poster and automatic camera reveal.
- Camera projection compensated for mobile sheet and desktop panel; desktop orbit and mobile touch/pinch support in configurator.
- Local vehicle geometry and Draco decoding; original meshes for brake caliper paint, body, lights and interior. Custom wheel visual designs remain conceptual.
- Exterior accessories have been simplified to supported material finishes. No separately rigged doors, hood, trunk, roof, spoiler or stitching.
- Distinct procedural garage/studio/landscape settings. Landscapes and driving physics are simulations, not photorealistic scans or real vehicle capabilities.
- GPU quality caps and reduced-motion support; no automatic sound. Touch release and focus-loss reset.
- **Verification:** JavaScript syntax checked; 51 model primitives decoded, imported and rendered with Blender. Desktop and 390px mobile layout inspected in browser. The available cloud browser has WebGL disabled, so actual interactive 3D camera, materials, game, screenshot and real iPhone multi-touch tests require a WebGL-enabled device.

## Asset attribution
Ferrari 458 Italia model by vicent091036, [original listing](https://sketchfab.com/models/57bf6cc56931426e87494f554df1dab6), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Three.js sample credits](https://github.com/mrdoob/three.js/blob/r170/examples/webgl_materials_car.html) and [media license record](https://github.com/mrdoob/three.js/issues/23089). Original model bundled from Three.js r170; materials, lighting, wheels and environments adapted. Poster rendered from same model in Blender. All Ferrari marks are incidental to the reference asset and do not imply endorsement.
Three.js MIT; Draco Apache 2.0; Lucide ISC; Tailwind MIT; GSAP subject to its published standard license terms. Barlow fonts are SIL Open Font License.
