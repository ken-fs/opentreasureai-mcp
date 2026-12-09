# HappyWan prompts: templates and tested examples

Prompt templates for [HappyWan](https://opentreasureai.com/happywan) and [HappyWan Prime](https://opentreasureai.com/happywan-prime), with the real prompts they come from. Every example here was run on [OpenTreasure](https://opentreasureai.com/) at 720p with the model's own sound, in one go, and is shown unedited. The 5-second clips are the ones on the two model pages; the 45-second clips were made on December 8, 2026.

Replace everything in `[brackets]`. The same templates work on both models: HappyWan Prime is the faster one (a 5-second clip in about a minute, a 45-second clip in about 9 to 10 minutes), HappyWan took 37 to 38 minutes for 45 seconds.

- [5-second templates](#5-second-templates): text to video, start from a photo, two reference photos
- [45-second one-take templates](#45-second-one-take-templates): story, chase, food, pet
- [The seven tested 45-second prompts](#the-seven-tested-45-second-prompts)

## 5-second templates

Three sentences are enough for a short clip: what happens, how the camera moves, what you hear.

### Text to video

```text
[Who or what], [doing what], [where and in what light]. [One camera move: handheld circle, slow push-in, side tracking shot], [one small detail that reacts: steam, puddles, hair], [how the moment ends]. [2 or 3 sounds, and music or "no music"].
```

**Rooftop dancer** · HappyWan · text to video · 720p 5 s with sound · [watch](https://opentreasureai.com/showcase-v3/happywan-rooftop-dancer.mp4)

[![Rooftop dancer, a 5-second HappyWan clip](https://opentreasureai.com/showcase-v3/happywan-rooftop-dancer.jpg)](https://opentreasureai.com/happywan)

```text
A street dancer pops and locks on a wet rooftop at blue hour, city lights glowing behind her. Handheld camera circles her once, puddles reflect the lights, she lands the last move and grins at the camera. Punchy hip-hop beat with sneaker squeaks.
```

**Ramen chef** · HappyWan Prime · text to video · 720p 5 s with sound · [watch](https://opentreasureai.com/showcase-v3/happywan-prime-ramen-chef.mp4)

[![Ramen chef, a 5-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-ramen-chef.jpg)](https://opentreasureai.com/happywan-prime)

```text
Inside a tiny ramen shop at night, the chef lifts noodles from the pot in one swift motion and steam bursts into the warm lamp light. Slow push-in to the bowl as rich broth is poured over the noodles. Sizzling, bubbling broth, quiet chatter.
```

### Start from a photo

Upload one photo as the first frame. Describe only what changes; the photo already says what things look like.

```text
Start from this photo. [What starts to move: wind, water, light], [what the person or subject does next], [a second small action]. The camera slowly [pulls back / glides forward / tilts up] to show [what comes into view]. [2 or 3 sounds], [no music].
```

**Wave from the terrace** · HappyWan · start photo · 720p 5 s with sound · [watch](https://opentreasureai.com/showcase-v3/happywan-positano-wave.mp4)

[![Wave from the terrace, a 5-second HappyWan clip](https://opentreasureai.com/showcase-v3/happywan-positano-wave.jpg)](https://opentreasureai.com/happywan)

```text
Start from this photo. A sea breeze moves his shirt, he laughs and looks out over the bay, then turns back to the camera and waves. The camera slowly pulls back to show more of the town. Wind, distant boats, no music.
```

**Sunken temple** · HappyWan Prime · start photo · 720p 5 s with sound · [watch](https://opentreasureai.com/showcase-v3/happywan-prime-sunken-temple.mp4)

[![Sunken temple, a 5-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-sunken-temple.jpg)](https://opentreasureai.com/happywan-prime)

```text
Start from this photo. Slow glide forward through the sunken temple, light shafts sway through the water, the golden fish scatter past the camera, and the far archway begins to glow. Muffled underwater sound, low ambient hum.
```

### Two reference photos

Upload two photos and point at them with `@Image1` and `@Image2`, for example a person and a product, or a character and a place.

```text
The [person or character] from @Image1 [stays as they are: same outfit, same helmet] and [uses / wears / rides] the [object or place] from @Image2 [where]. [Camera: close-up, then tilt up / side tracking shot], [one detail to linger on]. [2 or 3 sounds], no dialogue, no text.
```

**Checking the watch** · HappyWan · 2 reference photos, 9:16 · 720p 5 s with sound · [watch](https://opentreasureai.com/showcase-v3/happywan-watch-check.mp4)

[![Checking the watch, a 5-second HappyWan clip](https://opentreasureai.com/showcase-v3/happywan-watch-check.jpg)](https://opentreasureai.com/happywan)

```text
The man from @Image1 stands on the same sunny terrace and raises his wrist to check the watch from @Image2. Close-up of the open-gear dial ticking, then the camera tilts up to his smile. Sea breeze, soft ticking, no music, no text.
```

**Cat on the monorail** · HappyWan Prime · 2 reference photos, 9:16 · 720p 5 s with sound · [watch](https://opentreasureai.com/showcase-v3/happywan-prime-cat-monorail.mp4)

[![Cat on the monorail, a 5-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-cat-monorail.jpg)](https://opentreasureai.com/happywan-prime)

```text
The astronaut cat from @Image1, still in its helmet, rides the monorail from @Image2 through the rainy neon city at night. Side tracking shot alongside the train, the cat presses a paw to the window and watches the lights go by. Train hum, rain on glass, no dialogue.
```

## 45-second one-take templates

For a long clip, three things keep it on track:

- Open with "One continuous 45-second shot, no cuts" so the model does not split the clip into scenes.
- Give a beat for every 8 to 12 seconds (`0-10s: …`, `10-22s: …`) and keep the same people, place and props in every beat.
- Put spoken lines in quotes and list the sounds at the end.

We have only run these at 45 seconds; for a shorter clip, drop beats instead of squeezing them.

### Story in four beats (16:9 or 9:16)

```text
One continuous 45-second shot, no cuts. [Place and time of day, one detail that sets the mood].
0-10s: the camera follows [main character, with one thing that makes them easy to recognise] as they [first action], [one sound].
10-22s: they [meet someone / reach somewhere], [what happens], and say "[short spoken line]".
22-34s: [the middle of the story: a second action in the same place, with a small surprise].
34-45s: [how it ends], and the camera slowly [pulls back / rises] into a wide view of [the whole place].
Sound: [3 or 4 natural sounds], [light music, if any].
```

Based on: Seaside morning, Snow day.

### Chase or race (16:9 for cars, 9:16 for phones)

```text
One continuous 45-second shot, no cuts, cinematic action. [Place, weather, light].
0-8s: [two vehicles or runners, each described in a few words] wait at [the start], [the signal to go].
8-18s: they launch, the camera chases low behind them through [what they pass], [what flies up: spray, dust, sparks].
18-30s: they enter [a tunnel / a narrow road / a forest], [one of them] pulls alongside and [a look or a move].
30-38s: [a new threat or obstacle], both [drift / swerve / jump] around [a turn] onto [the last stretch].
38-45s: [who wins and how], [the crowd or the landscape reacts], and the camera rises into a wide shot.
Sound: [engines or footsteps], [the threat], [the crowd], no music / [music style].
```

Based on: Midnight street race, Cliff road chase.

### Food or making something, vertical (9:16)

```text
One continuous 45-second vertical shot, no cuts. [Where: a stall, a kitchen, a workshop], [light and atmosphere].
0-10s: handheld camera moves through [the surroundings] toward [the maker's spot], [the sound getting louder].
10-22s: [the maker, age and clothes in a few words] [the showy step: flips, pours, stretches], [people nearby react].
22-34s: they [finish it in two or three quick steps], [hand it over] and say to the camera: "[short spoken line]".
34-45s: [someone takes the first bite / picks it up], [the satisfying detail], and the camera pulls back as [the place carries on around them].
Sound: [the cooking or making sound], [crowd], [light music].
```

Based on: Night market, New York slice.

### A small moment with a pet or a child, vertical (9:16)

```text
One continuous 45-second vertical shot, no cuts. [A cosy place], [season or occasion].
0-10s: [the pet or child, described so it stays the same all the way through] [discovers something].
10-22s: they [try to get it / play with it], [what goes slightly wrong].
22-34s: [a person steps in or the surprise is revealed], [a short spoken line in quotes, if any].
34-45s: [the happy ending], and the camera slowly pulls back to show [the whole room].
Sound: [paws, paper, laughter], [soft music].
```

Based on: Christmas puppy.

## The seven tested 45-second prompts

### Midnight street race

[![Midnight street race, a 45-second HappyWan clip](https://opentreasureai.com/showcase-v3/happywan-45s-street-race.jpg)](https://opentreasureai.com/happywan)

HappyWan · 720p · 16:9 · 45 s with sound · one run, not edited · took about 37 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-45s-street-race.mp4)

```text
One continuous 45-second shot, no cuts, cinematic action. Midnight in a rain-soaked downtown, neon signs reflecting on wet asphalt. 0-8s: two cars idle side by side at a red light, a matte black sports car and an electric blue muscle car, engines revving, a girl in a leather jacket raises her arms between them. 8-18s: she drops her arms, tires scream and both cars launch, the camera chases low behind them as they weave through traffic, spray and sparks flying. 18-30s: they blast into a long tunnel, orange lights streaking overhead, the black car downshifts and pulls alongside, the driver glances over and grins. 30-38s: police sirens wail behind them, red and blue lights flood the tunnel exit as both cars drift sideways around a hairpin onto a bridge. 38-45s: the black car crosses a finish line painted on the bridge first, a crowd on the sidewalk erupts, and the camera rises into a wide shot of the glowing city skyline. Sound: roaring engines, screeching tires, turbo whistle, sirens, pounding electronic music, cheering crowd.
```

[Run this prompt on HappyWan](https://opentreasureai.com/happywan)

### Cliff road chase

[![Cliff road chase, a 45-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-cliff-chase.jpg)](https://opentreasureai.com/happywan-prime)

HappyWan Prime · 720p · 9:16 · 45 s with sound · one run, not edited · took about 9 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-cliff-chase.mp4)

```text
One continuous 45-second vertical shot, no cuts, high-speed action. Sunset on a winding mountain road high above the ocean. 0-10s: a red sports car rockets around a cliffside corner, the camera mounted low on its bumper, the guardrail inches away. 10-20s: two police cruisers burst out behind it with sirens blaring, the driver, a woman in sunglasses, checks the mirror and smirks: "Hold on.". 20-32s: she drifts through three tight hairpins in a row, smoke pouring off the rear tires, and one police car spins out into the gravel. 32-40s: the car launches over a crest, all four wheels leave the ground, it lands hard and keeps going. 40-45s: it dives into a tunnel in the mountain, the sirens fade behind, and the camera stops at the tunnel mouth as the red taillights disappear into the dark. Sound: screaming engine, tire squeal, sirens, wind, pounding drum score.
```

[Run this prompt on HappyWan Prime](https://opentreasureai.com/happywan-prime)

### Snow day

[![Snow day, a 45-second HappyWan clip](https://opentreasureai.com/showcase-v3/happywan-45s-snow-day.jpg)](https://opentreasureai.com/happywan)

HappyWan · 720p · 16:9 · 45 s with sound · one run, not edited · took about 38 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-45s-snow-day.mp4)

```text
One continuous 45-second shot, no cuts. A snow day in a small New England town, fresh snow on every roof. 0-10s: the camera follows two kids in bright winter coats racing a red sled down a hill, snow spraying, both screaming with joy. 10-22s: at the bottom their dad ambushes them with a snowball, they fight back and he falls backwards into a snowbank, laughing. 22-34s: the three of them build a snowman together, the little girl pushes in a carrot nose and shouts "He's perfect!". 34-45s: they stomp into a warm wooden house, mom hands out mugs of hot cocoa with marshmallows by a crackling fireplace, and the camera slowly pulls back through the frosty window as snow keeps falling. Sound: crunching snow, kids laughing, wind, fireplace crackle, soft acoustic music.
```

[Run this prompt on HappyWan](https://opentreasureai.com/happywan)

### Christmas puppy

[![Christmas puppy, a 45-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-christmas-puppy.jpg)](https://opentreasureai.com/happywan-prime)

HappyWan Prime · 720p · 9:16 · 45 s with sound · one run, not edited · took about 9 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-christmas-puppy.mp4)

```text
One continuous 45-second vertical shot, no cuts. Christmas morning in a cozy American living room, a decorated tree with warm fairy lights, snow falling outside the window. 0-10s: two kids in matching red pajamas run down the stairs and slide to a stop in front of the tree, gasping. 10-22s: their dad sets down a big box with a red bow; the box wobbles and a tiny bark comes from inside. 22-34s: the girl lifts the lid and a golden retriever puppy pops its head out, she screams "A puppy!" and her brother covers his mouth, both of them tearing up with joy. 34-45s: the puppy licks their faces as they hug it on the rug, mom laughs behind the camera, and the camera slowly pulls back to show the whole family by the glowing tree. Sound: kids laughing, puppy barks, crackling fireplace, soft Christmas music.
```

[Run this prompt on HappyWan Prime](https://opentreasureai.com/happywan-prime)

### New York slice

[![New York slice, a 45-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-pizza-shop.jpg)](https://opentreasureai.com/happywan-prime)

HappyWan Prime · 720p · 9:16 · 45 s with sound · one run, not edited · took about 9 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-pizza-shop.mp4)

```text
One continuous 45-second vertical shot, no cuts. A tiny old-school pizza shop in New York at night called "Nino's Corner Slice", a made-up shop: that name is the only text on the neon sign and on the apron, no other brand names or logos anywhere. A short line of customers waits inside. 0-10s: handheld camera pushes through the door toward the counter, the oven roaring. 10-22s: the pizza maker, a big friendly guy with flour on his apron, spins dough high above his head, catches it and stretches it on the counter, the customers cheer. 22-34s: he spreads sauce, throws on mozzarella, slides it into the brick oven on a long peel, then pulls out a bubbling pie and cuts a huge slice. 34-45s: he folds the slice on a paper plate and hands it to the camera: "Best slice in the city, my friend!", a hand takes it, the cheese stretches in a long pull, and the camera turns to the busy street outside. Sound: oven roar, crowd chatter, cheering, street traffic, an old jazz song on the radio.
```

[Run this prompt on HappyWan Prime](https://opentreasureai.com/happywan-prime)

### Night market

[![Night market, a 45-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-night-market.jpg)](https://opentreasureai.com/happywan-prime)

HappyWan Prime · 720p · 9:16 · 45 s with sound · one run, not edited · took about 10 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-night-market.mp4)

```text
One continuous 45-second vertical shot, no cuts. A busy night market, warm string lights and steam everywhere. 0-10s: handheld camera weaves through the crowd toward a small food stall, sizzling sounds getting louder. 10-22s: the cook, a cheerful middle-aged man in a white apron, slaps dough onto a hot griddle, flips a scallion pancake high into the air and catches it, the crowd cheers. 22-34s: he cracks an egg onto it, brushes on sauce, folds it with quick hands and slides it into a paper bag, smiling at the camera: "Careful, it's hot!". 34-45s: a hand takes the bag, takes a big bite, the crust crackles, and the camera pulls back as the stall glows in the middle of the moving crowd. Sound: griddle sizzle, crowd chatter, cheering, light street music.
```

[Run this prompt on HappyWan Prime](https://opentreasureai.com/happywan-prime)

### Seaside morning

[![Seaside morning, a 45-second HappyWan clip](https://opentreasureai.com/showcase-v3/happywan-45s-seaside-morning.jpg)](https://opentreasureai.com/happywan)

HappyWan · 720p · 16:9 · 45 s with sound · one run, not edited · took about 37 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-45s-seaside-morning.mp4)

```text
One continuous 45-second shot, no cuts. Early morning in a small seaside town. 0-10s: the camera follows a young woman on a red bicycle rolling down a cobbled hill, her bell rings, gulls call overhead. 10-20s: she stops at a tiny bakery, the old baker hands her a paper bag of warm bread, they both laugh and she says "Good morning!". 20-32s: she rides along the harbour past bobbing fishing boats while a small dog runs beside her, barking happily. 32-45s: she reaches the end of the pier, steps off the bike, tears off a piece of bread and looks out at the sunrise over the sea, and the camera slowly rises into a wide view of the whole town. Natural sound: tyres on stone, waves, gulls, light acoustic guitar.
```

[Run this prompt on HappyWan](https://opentreasureai.com/happywan)

## Try them

Open [HappyWan](https://opentreasureai.com/happywan) or [HappyWan Prime](https://opentreasureai.com/happywan-prime), paste a prompt and pick the length. New accounts get 100 free credits. A 5-second HappyWan clip is 70 credits at 480p and 140 at 720p (HappyWan Prime: 105 and 210); longer clips cost more, and the price is on the button before anything is made.

Prompts and templates are free to copy and change (MIT, same as the rest of this repo).
