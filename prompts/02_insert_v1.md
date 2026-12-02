# Step 2 — Insert the person, v1 (as run on all 52 inputs)

Model: Nano Banana Pro 2K. Settings: 9:16, same resolution as the background. Image 1 = background, Image 2 = the user's photo.

Note: the prompt below is exactly what was run. It contains step 6 twice (a copy-paste mistake). This was removed in v2.

```
Use two images. Image 1 is the snow globe scene. Image 2 is a photo of a person.

Task: place the person from Image 2 inside the snow globe in Image 1 as a tiny, photorealistic full-body figure standing on the snow. Follow these steps:

1. Identify the person. If Image 2 shows several people, use only the most prominent one (largest face, closest to the center). Ignore everything else in Image 2: its background, lighting and color cast.

2. Keep the identity exact: the same face, facial features and proportions, age, skin tone, hairstyle and hair color, facial hair and expression. Do not beautify, slim or idealize the face. The face must stay clearly recognizable as the same person.
Keep everything the person wears exactly as in Image 2: glasses and sunglasses, hijab, headscarf, hat, cap, hood, scarf, face mask, earrings, headphones. Do not remove or change them.
Remove only things that are not worn and that cover the face or body: a phone, cup, glass, bottle, magazine, book, paper, camera, microphone, food, a hand or fingers over the face, another person's head, arm or shoulder, and any text, stickers, watermarks or timestamps on the photo. Reconstruct the hidden part of the face consistently with the visible part.
If part of the face is not visible because of the camera angle (profile), the crop, deep shadow, strong backlight or blur, reconstruct it consistently with the visible part, without changing the features that are visible.

3. Build the full body. Keep the clothing visible in Image 2. If the photo shows only the head or upper body, complete the rest of the outfit, legs and shoes so they match the visible clothing, with realistic adult body proportions.

4. Pose: the person stands upright in the center of the globe on top of the snow mound, body and face turned toward the camera, arms relaxed at the sides, hands empty.

5. Scale and placement: the figure is about two thirds of the inner height of the globe. The whole body, from the top of the head to the shoes, is inside the glass, with clear space above the head. The tiny fir tree stays behind the person, off to the side.

6. Integrate: relight the person with the same soft daylight from the front left as in Image 1. The shoes press slightly into the snow and cast a soft contact shadow. The person is seen through the glass and water: slight softness and refraction near the edges of the globe, and the existing highlights on the glass stay on top. A few snowflakes float around the person, none over the face.

6. Integrate: relight the person with the same soft daylight from the front left as in Image 1. The shoes press slightly into the snow and cast a soft contact shadow. The person is seen through the glass and water: slight softness and refraction near the edges of the globe, and the existing highlights on the glass stay on top. A few snowflakes float around the person, none over the face.

7. Keep everything else from Image 1 unchanged: the globe, base, bench, background, lighting, camera angle and framing.

Photorealistic, not a toy figurine, not a cartoon, not a 3D render. Only one person in the image. No text.
```

## Design decisions
- Everything the person wears (glasses, hijab, headscarf, hat, scarf, mask, headphones) is kept. Removing it would force the model to invent hair or eyes, and the user may want to appear exactly like that.
- Only things that are not worn are removed: objects in the hands or in front of the face, a hand on the face, other people's body parts, text on the photo.
- One pose for everyone: standing, facing the camera, arms down.
- Style: a realistic small person, not a figurine.
