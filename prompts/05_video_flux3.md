# Step 3 — Video, FLUX 3 Video (Black Forest Labs)

Image-to-video. Start frame: the v2 result for input #16. Duration: 10 s, 9:16.

The MAGI-2 prompt was rewritten for FLUX 3, following its prompting guidance:
- FLUX 3 can put several shots and angles into one generation, so the prompt asks for **one continuous unbroken shot, no cuts**.
- One flowing paragraph that describes a sequence of states, instead of a list with timecodes.
- One clear event, with motion passing from one thing to the next: the snow rises → the person notices → catches a snowflake.
- Audio is generated together with the video, so the sound is described in the prompt.
- More life for the person than in the MAGI-2 version (there the person only breathes and lifts the head), but only low-risk motion: breathing, a small head lift, one hand at chest height. No walking, turning, waving near the face or big smile.

```
One continuous unbroken shot, static camera, no cuts. The snow globe sits perfectly still on the snowy bench like a souvenir on a shelf, the snow settled inside and the person standing motionless. Then, as if by magic, the snow lifts from the mound and swirls slowly through the water around the person, while the warm string lights in the blurred background flicker on one by one. The person comes to life: takes a slow breath, blinks, lifts the head slightly to watch the swirling snow, then raises one open hand at chest height, catches a falling snowflake on the palm and looks back at the camera as the snow gently settles. In the last seconds the camera slowly pulls back to reveal more of the snowy bench. The person keeps the same face, hairstyle and clothing; the face stays turned toward the camera and is never covered by snow; the globe, wooden base and bench keep their exact shape. Sound: a quiet music box melody, soft muffled winter wind and a faint glassy shimmer as the snow rises.
```

Note: the MAGI-2 and FLUX 3 clips use different prompts, so comparing them compares "model + prompt", not the models alone.
