# Step 2 — Insert the person, v2

Model and settings are the same as v1. Each change targets one failure type found in v1 (see the README).

| Change | Target failure |
| --- | --- |
| "tiny" → "small … with realistic adult proportions" | "tiny" pushed the model toward a toy figure and a small scale |
| Proportions as numbers: head ≈ 1/7 of height, legs ≈ 1/2; "do not enlarge the head even if the photo shows only the face" | short legs, big head |
| Scale by visual anchors instead of a percentage: "as tall as fits, top of the head about half a head below the top of the glass, legs fully above the snow" | figure too small, waist-deep in snow |
| Skin marks (tattoos, vitiligo, piercings) only where visible in the photo; hidden parts covered by clothing (long trousers or skirt, closed shoes) | invented tattoos / vitiligo, no trousers. Fixed the trousers only: #19 and #20 still get invented marks |
| "Do not add a smile", eye color in the identity list, "open eyes look in the same direction" | added smile, changed eye color, squint |
| Frontal and three-quarter faces keep their angle; profile → three-quarter view | profile kept, face turned away |
| Duplicate step 6 removed | — |

```
Use two images. Image 1 is the snow globe scene. Image 2 is a photo of a person.

Task: place the person from Image 2 inside the snow globe in Image 1 as a small, photorealistic full-body figure with realistic adult proportions, standing on top of the snow. Follow these steps:

1. Identify the person. If Image 2 shows several people, use only the most prominent one (largest face, closest to the center). Ignore everything else in Image 2: its background, lighting and color cast.

2. Keep the identity exact: the same face, facial features and proportions, age, skin tone, eye color, hairstyle and hair color, facial hair. Do not beautify, slim or idealize the face. The face must stay clearly recognizable as the same person.
Keep the facial expression from Image 2. Do not add a smile and do not make an existing smile bigger. Open eyes look in the same direction, no squint.
Keep tattoos, piercings, freckles, birthmarks, vitiligo and other skin marks only where they are visible in Image 2. Do not copy or extend them to the arms, legs, neck or any other place that is not visible in Image 2. No hair on the face unless Image 2 shows it there.
Keep everything the person wears exactly as in Image 2: glasses and sunglasses, hijab, headscarf, hat, cap, hood, scarf, face mask, earrings, headphones. Do not remove or change them.
Remove only things that are not worn and that cover the face or body: a phone, cup, glass, bottle, magazine, book, paper, camera, microphone, food, a hand or fingers over the face, another person's head, arm or shoulder, and any text, stickers, watermarks or timestamps on the photo. Reconstruct the hidden part of the face consistently with the visible part.
If part of the face is not visible because of the camera angle (profile), the crop, deep shadow, strong backlight or blur, reconstruct it consistently with the visible part, without changing the features that are visible.

3. Build the full body. Keep the clothing visible in Image 2. Complete everything that is not visible in Image 2 with clothing that matches the visible outfit: long trousers, jeans or a long skirt, and closed shoes. No bare legs and no shorts unless Image 2 shows them.
Proportions as in a normal full-length photo of an adult: the head is about one seventh of the total height, and the legs from hip to heel are about half of the total height. Even if Image 2 shows only the face, do not enlarge the head and do not shorten the legs. Not chibi, not a big-headed figurine.

4. Pose: the person stands upright in the center of the globe on top of the snow mound, body turned toward the camera, arms relaxed at the sides, hands empty. Head angle: if the face in Image 2 is frontal or turned three-quarters, keep that angle. If it is in profile or turned more strongly, turn the head to a three-quarter view toward the camera so that both eyes are visible.

5. Scale and placement: make the figure as tall as fits inside the globe. The shoes stand on the surface of the snow mound, and the top of the head is about half a head below the top of the glass. The whole body, from the top of the head to the shoes, is inside the glass. The legs and shoes are fully visible above the snow; the snow covers only the soles. The tiny fir tree stays behind the person, off to the side.

6. Integrate: relight the person with the same soft daylight from the front left as in Image 1. The shoes press slightly into the snow and cast a soft contact shadow. The person is seen through the glass and water: slight softness and refraction near the edges of the globe, and the existing highlights on the glass stay on top. A few snowflakes float around the person, none over the face.

7. Keep everything else from Image 1 unchanged: the globe, base, bench, background, lighting, camera angle and framing.

Photorealistic small person, not a toy figurine, not a cartoon, not a 3D render. Only one person in the image. No text.
```

Why anchors instead of a percentage: v1 asked for "two thirds of the inner height" and the failed cases came out at about 50–55%. Also, a much larger figure does not physically fit: the snow mound takes the bottom of the globe and there must be a gap above the head.
