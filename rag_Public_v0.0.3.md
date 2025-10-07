# RAG Knowledge Base (Public Plus v0.0.0)
_Last updated: 2025-09-22 (America/Chicago)_

This document centralizes technical and creative reference material for public use.
Each section is self-contained with unique headers for stable anchors.
This RAG is lazy-loaded; ask for a section by name to load it.
---

## Table of Contents
- [Google Flow: Reference Guide](#google-flow-reference-guide-wip-v000)
- [Google Flow: Prompt Library](#-google-flow-prompt-library-rag-v000)
- [Whisper.ai: Transcribing Audio & Video](#-whisperai-transcribing-audio--video-rag-v000)
- [AudioCraft & MusicGen System](#-audiocraft--musicgen-system-rag-v001)
- [Lightgun & Emulation Tools](#lightgun--emulation-tools-rag-v000)
- [Texas Commercial Fire Detection RAG](#-texas-commercial-fire-detection-rag-v000)
- [Cinematography & Prompting Guide](#-cinematography--prompting-guide-rag-v100)
- [Google Flow: "Ingredients to Video" Workflows](#google-flow-ingredients-to-video-workflows-rag-v000)
- [Appendix: Creative Asset Library](#appendix)
- [Appendix: Prompt Factory: Persona Roles](#prompt-factory-persona-roles-v100)
- [Appendix: Prompt Factory: Prompt Schema](#prompt-factory-prompt-schema-v100)

---
---

#### Google Flow: Reference Guide (WIP) (v0.0.0)

## 🧠 What is Google Flow?

**Google Flow** (formerly known as **VideoFX**) is an AI-powered video generation tool developed by Google Labs. It allows users to:

* Create **cinematic clips and scenes** using prompts or images.
* Leverage **Google's generative AI models**, including **Veo 2** (legacy), **Veo 3**, Imagen, and Gemini.
* Build coherent **storytelling experiences** with cinematic continuity.

---

## 📊 Overall Pipeline Overview

This diagram provides a high-level visual of the entire Google Flow creative process, from initial concept to final video output, highlighting the iterative nature of refinement.

**(Refer to Image: `rag.png`)**

---

## 🚀 Getting Started

1.  Visit: [labs.google/flow](https://labs.google/flow)
2.  Sign in with a **Google account** (first-time users must link).
3.  Access the **dashboard** to:
    * Start a **New Project**.
    * Review **Past Projects** in your **My Library**.

---

## 🎥 Project Generation Modes

### 1. **Text to Video**
* Type a detailed prompt.
* Include descriptions of **visuals**, **sound**, **speech**, and **camera** movement.
* Supported by **Veo 3** (with Beta Audio support).

### 2. **Frames to Video**
* Upload a starting image as the first frame for your video.
* **Veo 3** now supports adding speech to first-frame generations.
* A cropping tool is available to handle non-landscape images.

### 3. **Ingredients to Video** *(Ultra only)*
* Upload image references for **characters, objects, or styles**.
* Maintains **visual consistency** across clips.

---

## 🧩 Clip Length & Stitching

* **Veo generates ~8 second clips by default**.
* Use **Scenebuilder**'s **Extend** or **Jump** tools to combine clips into longer videos.
* Plan your sequence in advance for narrative flow.

---

## 🏗️ Workflow & Scenebuilder

### Clip Creation
* Start with your preferred generation method.
* The UI supports generating five videos concurrently and groups them by prompt.

### Scenebuilder
* Combine multiple clips into a **narrative sequence**.
* Use tools like:
    * **Extend**: Continue a clip seamlessly using the last 24 frames.
    * **Jump to**: Transition between scenes with continuity.
* Now includes sound support for Veo 3 clips.

### Editing Features
* Add **music**, **transitions**, **captions**, or **motion effects**.
* Use **camera controls**: pan, dolly, zoom.

---

## 🎙️ Models & Audio

* Flow uses multiple models, evolving from **Veo 2** to the current primary model, **Veo 3**.
* **Veo 3** handles Text-to-Video, first-frame-to-video, and includes **Beta Audio**.
* **Beta Audio**:
    * Include **ambient noise, music, or speech** in your prompt.
    * Audio is still in development and may not always generate sound.
    * Speech works best with slightly longer transcripts and can sometimes trigger unwanted subtitles.
    * Speech is muted on generations identified as containing minors.

---

## 🚀 Generation Modes: Fast vs Quality

* **Veo 3 - Fast**: ~20 credits. A faster, lower-cost option available for **Text-to-Video** and **Frames-to-Video**.
* **Veo 3 - Quality**: ~100 credits. Offers higher fidelity and is the primary mode for cinematic storytelling with audio.

---

## 💳 AI Credits & Cost Management

* **Google AI Ultra Subscribers**: Receive **25,000 monthly AI credits** (as of August 18, 2025).
* **Google AI Pro Subscribers**: Receive a smaller monthly credit allotment, which includes a number of Veo 3 generations.
* **Credit Top-Ups**: Pro subscribers who run out of credits before their monthly refresh can now purchase top-ups directly from their profile page.
* **Failed generations** do not consume credits.

---

## 🎭 Prompt Best Practices

* Add emotional cues like **“tense,” “joyful,” “calm”**.
* Use cinematic terms: **“aerial shot,” “documentary style,” “dolly in”**.
* Include camera motion and time of day for visual consistency.

---

## 🔊 Audio Behavior Notes

* Audio only activates at **first frame** of a clip.
* If using dialogue, repeat it in each segment.
* No mid-clip audio continuation currently.
* Speech is muted on generations identified as minors.
* Longer transcripts tend to produce better speech results.

---

## 📋 Planning & Batch Processing

* **Storyboard** your video in 8–10 sec segments.
* Generate multiple clips at once (batch prompts).
* Select best versions for assembly in Scenebuilder.
* Helps optimize credit usage and visual flow.

---

## 🗺️ Visual Workflow Diagram

> Start → Sign In → New Project → Choose Method (Text / Frames / Ingredients)
>      → Enter Prompt(s) → Generate Clip(s) → Refine/Edit Clip(s)
>      → Use Scenebuilder (Extend / Jump) → Add Effects / Audio
>      → Export (GIF/720p/1080p) → Done

---

## 📝 Storyboard Template (8-sec Segments)

**Scene 1:**
  - **Description:** Aerial view of city skyline
  - **Camera Motion:** Zoom out
  - **Mood/Emotion:** Calm
  - **Audio Cue:** Ambient hum
  - **Transition Type:** Fade

**Scene 2:**
  - **Description:** Couple arguing in cafe
  - **Camera Motion:** Dolly in
  - **Mood/Emotion:** Tense
  - **Audio Cue:** Soft piano
  - **Transition Type:** Cut

**Scene 3:**
  - **Description:** Rain starts falling
  - **Camera Motion:** Static
  - **Mood/Emotion:** Sad
  - **Audio Cue:** Raindrops
  - **Transition Type:** Crossfade
---

## 🧠 Prompt Variants Table

**Base Prompt: A woman walks through a forest at dusk**
  - **Variant:** ...at dawn
  - **Expected Change:** Brighter lighting, morning mood
  - **Variant:** ...cinematic lens flares
  - **Expected Change:** Added visual style
  - **Variant:** ...handheld shaky cam
  - **Expected Change:** Grittier, more raw vibe
  - **Variant:** ...soft piano music
  - **Expected Change:** Calm mood
  - **Variant:** ...ominous synth drone
  - **Expected Change:** Mood shift from calm to tense

---

## 🧪 Clip Debug Checklist

**Issue: No video output**
  - **Likely Cause:** UI or session timeout
  - **Fix Recommendation:** Refresh Flow or relogin

**Issue: Audio missing**
  - **Likely Cause:** Prompt lacks audio or not in Quality Mode
  - **Fix Recommendation:** Use Quality Mode and add clear audio cue at start

**Issue: Blurry video**
  - **Likely Cause:** Fast Mode artifacting
  - **Fix Recommendation:** Switch to Quality Mode for better fidelity

**Issue: Inconsistent characters**
  - **Likely Cause:** Missing Ingredients or underdescribed prompt
  - **Fix Recommendation:** Upload visual reference or reinforce style repeatedly

**Issue: Cutoff motion**
  - **Likely Cause:** Short prompt or improper camera movement
  - **Fix Recommendation:** Extend clip using Scenebuilder or adjust prompt

**Issue: Stuck on generation**
  - **Likely Cause:** Too complex or unsupported prompt
  - **Fix Recommendation:** Simplify or break into smaller prompts

---

## 🧑‍💼 User Roles & Use Cases

**Role: Content Creator**
  - **Use Case:** Short films, trailers, music videos
  - **Strategy:** Storyboard narrative clips, use audio-rich prompts

**Role: Educator**
  - **Use Case:** Animated lessons or visual metaphors
  - **Strategy:** Use clear visuals + narration prompts

**Role: Marketer**
  - **Use Case:** Product demos, promo spots
  - **Strategy:** Leverage “product explainer” prompts with upbeat music

---

## 🔗 Advanced Prompt Chaining Strategies

**Purpose: Create multi-clip narratives with emotional, visual, and spatial continuity.**

**1. Sequential Prompting:**
   - Write each clip prompt to include the closing action or emotion of the prior clip.
   - **Clip 1:** A lone traveler walks into a canyon, looking nervous.
   - **Clip 2:** Inside the canyon, the traveler’s torch flickers. Shadows dance.

**2. Echoing Elements:**
   - Repeat keywords and visual motifs for consistency:
   - **Characters:** "elderly man in trench coat"
   - **Colors:** "burnt orange sunset"
   - **Props:** "vintage camera in his hand"
---

#### **Advanced Prompting: The Cinematic Storytelling Workflow**

Based on recent testing, the most effective method for creating clear and engaging narrative videos in VEO3 is to think like a film director. Instead of writing one long prompt, break your scene into a sequence of shorter, focused shots.

**The Problem: The "Shared View" Challenge**
A common failure mode is creating a scene where the character reacts to something (like a phone screen), but the viewer never clearly sees what they are reacting to. This creates a narrative disconnect.

**The Solution: A Multi-Shot Sequence**
To solve this, build your scene using a sequence of cinematic shots. This ensures the viewer follows the story logically. A proven sequence is:

1.  **The Wide Shot (Establish):** Start with a wide shot to establish the character and their environment.
2.  **The Medium Shot (Action):** Move to a medium shot to show the character beginning to interact with the key object.
3.  **The Close-Up (Reaction):** Use a close-up on the character's face to capture their emotional reaction.
4.  **The Insert Shot (Reveal):** Follow the reaction with an extreme close-up of the object itself, revealing to the viewer exactly what the character is seeing.

By implementing these changes, our system will be better equipped to produce high-quality, engaging video content that tells a clear story, directly reflecting the valuable lessons we've learned together in this session.
---

## 💾 Export Tips & Formats

**Format: GIF**
  - **Use Case:** Social teasers, memes
  - **Notes:** Loops easily, small size

**Format: MP4 720p**
  - **Use Case:** Draft reviews, mobile sharing
  - **Notes:** Balance of size + quality

**Format: MP4 1080p**
  - **Use Case:** Final cuts, presentations
  - **Notes:** Best fidelity, larger size

---

## 📤 Download & Share

* Auto-saves every clip and project
* Export options: GIF, 720p and 1080p MP4s

---

## 🔐 Watermark & Credits

* All outputs include SynthID watermarks (invisible).
* Visible watermarks are shown for Pro plan users but not for Ultra plan users.

---

## 🌐 Availability & Language

* Must be 18+ years old.
* Available in 70+ countries.
* VPNs cannot bypass region restrictions.
* Prompts must be written in English only.

---

## 🏢 Workspace & Business Access

* Google AI Ultra is available via Workspace for Business, bundled with Flow and other AI tools.

---

## 📺 Flow TV & Community

* View community creations using Flow TV.
* Official Discord #flow server available for community sharing & tips.

---

## 🛑 Requirements & Access Notes

* Access requires a Google AI Pro or AI Ultra subscription.
* Ultra plan unlocks: Ingredients to Video, more credits, and higher model fidelity.
* Best experience in Chromium-based browsers (e.g., Chrome, Edge).

---

## 🎬 Prompt Recipes & Templates

* **Cinematic Travel Clip:** Aerial shot of a coastal town at golden hour, waves crashing, people walking dogs, cinematic lens flares, tranquil background music, documentary style.
* **Short Film Drama Scene:** Two characters argue in a dimly lit diner, 1950s Americana setting, rain tapping on window, intense emotional tone, dolly zoom on main character’s face, dramatic string music.
* **Product Promo / Explainer:** Rotating view of a sleek new smartwatch, floating UI elements showing heart rate, notifications, bright minimalist background, upbeat tech music, voiceover narration starts at frame 1.

---

## 🌐 Veo 3 Ecosystem & Related Tools

While Google Flow is a dedicated platform for advanced video generation, the underlying **Veo 3 model** is also being integrated into other Google products, expanding its availability for different use cases.

* **Google Photos**: The "Photo to video" feature is being upgraded with Veo 3. This is accessed via a new **"Create tab"** in the app and allows users to generate high-quality clips from their still images. Access is tiered, with free users getting limited daily generations and Google AI Pro/Ultra subscribers receiving more.
* **Google Vids (Workspace)**: This is a new AI-powered video creation application for Google Workspace. It will also feature a Veo 3-powered tool to turn images into short videos. A basic version of the Vids editor, without the AI features, is planned for a no-cost release.

---

## 🔗 Official Resources & Links

* **Official Update Log:** [Stay up-to-date with changes in Flow](https://support.google.com/labs/answer/16358089?hl=en)
* **Official X (Twitter):** [@FlowbyGoogle](https://x.com/FlowbyGoogle)
* **The Keyword (Google Blog):** [Google Labs Section](https://blog.google/technology/google-labs/)
* **Main Product Page:** [labs.google/flow](https://labs.google/flow)

---

## 📜 Version History & Key Updates

* **December 19, 2024:** The product, originally named **VideoFX**, is announced on Discord.
* **March 10, 2025:** A **"My Library"** feature is added, and **Veo 2 - Fast Mode** is introduced.
* **March 27, 2025:** The **Image-to-Video** feature is launched.
* **May 20, 2025:** VideoFX is officially rebranded to **Flow**.
* **May 25, 2025:** Veo 3 access is expanded to Pro subscribers (10 generations) and increased for Ultra subscribers (83 to 125 generations).
* **June 9, 2025:** "Veo 3 - Fast" mode is officially named and "Experimental Audio" is renamed to "Beta Audio".
* **July 7, 2025:** Speech support is added to first-frame to video, and credit top-ups are enabled for Pro users.
* **August 18, 2025:** Monthly AI credits for Ultra subscribers are **doubled to 25,000**.
* **September 9, 2025**: Added "Veo 3 Ecosystem & Related Tools" section to document the model's integration into Google Photos and the announcement of Google Vids for Workspace, based on official blog posts.
---
---

#### 🎬 Google Flow: Prompt Library (RAG) (v0.0.0)

### Elderly Woman Stand-Up Prompts (RAG)
source: Prompt Info.md
version: v1.0.0
tags: [Google Flow, Comedy, Elderly, Veo3, Stand-Up, Verified]
status: ✅ Verified Working
style: Golden Girls meets Netflix Comedy Special
tone: Playful, classy, scandalous, confident
notes: |
  All clips generated successfully using Flow with Veo3.
  Excellent performance in mood, delivery pacing, and ambient detail.
  Multiple clips stitched for coherent multi-joke set.
  Minor regeneration on final punchline clip for comedic emphasis.

prompt_set:
  - scene: Popcorn Joke
    description: |
      Stylish elderly woman with silver-blue hair, sparkly dress, and a "Not Dead Yet" neon sign.
      She leans toward the mic and says: “Why are men like popcorn? They satisfy you… but only for a little while.”
    camera: Slow dolly push-in from center aisle. Slight zoom on punchline.
    style: Warm, nostalgic lighting. Golden Girls meets Netflix special.

  - scene: Boo-Bees Joke
    description: |
      Same woman in same lounge setting. She delivers: “What kind of bees produce milk? Boo-bees.”
    camera: Subtle dolly forward. Close-up on wink.
    style: Playful, scandalous, Betty White after dark.

  - scene: Three Inches Joke
    description: |
      With a smirk, she says: “What’s the difference between ‘Oooh!’ and ‘Aaah!’? …About three inches.”
    camera: Slow push-in. Tight zoom on mischievous wink.
    style: Velvet-lounge aesthetic. Flirty, fearless, unbothered.

  - scene: Mic Drop / Twerking
    description: |
      She yells: “Come on—we're not dead yet!” and starts twerking in rhinestone sneakers.
    camera: Wide shot with crowd reactions and slow clap close-up.
    style: Full send. Betty White meets Cardi B. Triumphant and scandalously joyful.

model_behavior_notes: |
  - Veo3 handled lighting and ambient cues extremely well.
  - Speech delivery matched tone and comedic timing.
  - "Mic drop" moment was well-executed; minimal dead space.

### Medusa Salon Apocalypse (RAG)
source: Prompt Info.md
version: v1.0.0
tags: [Google Flow, Comedy, Medusa, POV, Veo3, NeedsDebug]
status: ⚠️ Needs Debug
style: Handheld vlog + surreal salon disaster
tone: Sarcastic, anxious, comedic
notes: |
  - The "Gorgon" visual was generally successful.
  - Turning-to-stone effect failed across all attempts.
  - Dialogue timing, environmental effects, and voiceover behavior mostly worked.
  - Recommend retry with audio-first prompts or simpler scene focus.

prompt_set:
  - scene: Glow-Up Regret
    description: |
      Medusa-like Gorgon wearing oversized hoodie and triple-dark sunglasses stands outside "Bliss Blowout Bar" sipping a mocha frappuccino. Voiceover: "I just wanted a glow-up. Instead, I caused a salon apocalypse."
    camera: Handheld POV, subtle sway. Exterior salon with bright LA-style light.
    audio: Light lofi pop, distant traffic.

  - scene: Entering Salon
    description: |
      Gorgon walks into the salon; snake named Penelope sips her frappuccino. Nervous muttering and influencer chatter. Dialogue: "Okay. No eye contact. No sudden movements. No turning people to stone."
    camera: Handheld POV. Light door chime. Interior salon action.
    audio: Lofi pop + background influencer noise.

  - scene: Receptionist Turns to Stone (Multiple Versions)
    description: |
      Peppy receptionist greets her, then freezes into marble mid-wave. Influencers scream, spray tan hose malfunctions. Medusa says: "Oops. She made eye contact. That’s on her."
    camera: Handheld POV. Rapid shift to shock and chaos.
    audio: "CRACK!" sound, screams, malfunctioning hose.
    variations: Multiple timing and delivery versions tested.

  - scene: Manager Support
    description: |
      Salon manager in glitter gloves says: "You came to the right place. We had a banshee in here last Tuesday." Medusa replies, "I just want curtain bangs." Snake: "She’s earned them."
    camera: Handheld walkthrough. Stylists frozen in background.
    audio: Calm dialogue, faint lobby screams.

model_behavior_notes: |
  - Gorgon visuals mostly stable but overly literal (snake-face instead of glam).
  - Eye-contact trigger logic did not translate into visual change.
  - Dialogue sync and ambient chaos were effective.
  - Retry with "implied transformation" instead of direct request.

### Alien + Jellyfish Vlogs (RAG)
source: Prompt Info.md
version: v0.0.0
tags: [Google Flow, Sci-Fi, POV, Alien, Jellyfish, Veo3, Verified]
status: ✅ Verified Working
style: Handheld vlog, surreal monologue, character-based sci-fi
tone: Dry humor, philosophical, oddball charm
notes: |
  - All prompts successfully generated with stable characters.
  - Visual fidelity high, especially with bioluminescent effects and ambient noise.
  - Alien prompt reused in Mario sketch (same punchline).
  - Jellyfish monologue became an unexpected standout—visually abstract, yet emotionally resonant.

prompt_set:
  - scene: Alien Garage Vlog
    description: |
      Realistic gray alien in a dim, dusty garage holding a selfie stick. Harsh light from a single bulb casts deep shadows. He tells the joke: "What do you call an Italian hooker? A pasta-tute." Pauses, shrugs.
    camera: Handheld POV, shaky vlog style.
    audio: Light ambient hum, traffic outside.

  - scene: Jellyfish Monologue
    description: |
      Translucent jellyfish-being floats in a flooded cyberpunk alley. Neon water reflects bioluminescent pulses. He says: "This timeline’s flavor? … Suboptimal. But I float on. Name’s Plax. You’ll remember me."
    camera: Gentle float cam with alley reflection overlays.
    audio: Wet gurgling, rain drip, distant hums, cat yowl.

model_behavior_notes: |
  - Alien gestures and comedic timing synced unusually well.
  - Jellyfish voice delivery paired fluidly with floating visual.
  - Background effects and ambient layering elevated immersion.
  - No content or model policy issues encountered.

### Comedy Toy Parody Series (RAG)
source: Prompt Info.md
version: v0.0.0
tags: [Google Flow, Comedy, Parody, Adult Swim, Toys, Verified]
status: ✅ Verified Working
style: Toy commercial parody meets late-night stand-up
tone: Surreal, cheeky, flirty, absurdist
notes: |
  - All prompts produced stylistically coherent videos with strong Adult Swim parody feel.
  - Sparkle overlays, canned laughter, and toy-commercial visual clichés were faithfully recreated.
  - Punchlines delivered with dramatic timing and intentional awkwardness.
  - Excellent candidates for character-based mini-series or serialized shorts.

prompt_set:
  - scene: Barbie Pickup Line
    description: |
      Plastic doll character in glittery dress turns to camera and says: “Is that a mirror in your pocket? Because I can see myself… in your pants.” Dramatic sparkle overlay and canned laughter.
    camera: Dolly zoom-in, soft lens blur. Toy ad framing.
    audio: Sparkle ping, soft laughter, plastic gasp, “Oh my gosh!” offscreen.

  - scene: Hotdog Diva
    description: |
      Glamorous woman in a hotdog costume performs stand-up in a retro club. Says: “How does a wiener go camping? …In a Wiener-bago.” Flickering neon sign reads “Buffed & Bunned.”
    camera: Static front row with slow dolly push-in.
    audio: Rimshot, crowd chuckle, light stage jazz.

  - scene: Fork & Spoon Sitcom
    description: |
      Silver fork in boxers says: “My wife asked me to spoon in bed… but I’d rather fork.” Spoon throws napkin. Set styled like 1950s sitcom with laugh track and toaster ding.
    camera: Static sitcom framing, pastel kitchen.
    audio: Romantic jazz, laugh track, prop sounds.

  - scene: Cinderella Flirt
    description: |
      Modern Cinderella says: “Want to see if it fits?” while gazing at her slipper. Harp sound and sparkle as punchline lands.
    camera: Soft focus zoom-in.
    audio: Harp twinkle, light sparkle, upscale ambiance.

model_behavior_notes: |
  - Veo3 nailed parody tone and dramatic zoom timing.
  - Consistent use of background sound matched genre.
  - Characters showed stable facial expressions and costume design.
  - Great prompt candidates for recurring comedic archetypes.

### Final Mixed Batch Prompts (RAG)
source: Prompt Info.md
version: v0.0.0
tags: [Google Flow, Comedy, Parody, MixedCharacters, DarkHumor, Verified]
status: ✅ Verified Working
style: Dark comedy, surreal realism, character-driven shorts
tone: Dry, absurd, melancholic, sarcastic
notes: |
  - Prompts explore deeper emotional tones (sadness, dread, loneliness) while preserving comedic beats.
  - Every prompt worked well visually and tonally with minimal tweaking.
  - Strong creative direction with handheld POV, parody filter use, and deliberate awkward pacing.

prompt_set:
  - scene: Snowman Doom Joke
    description: |
      Realistic snowman in twilight yard smiles nervously as snowblower roars to life. Says: “Why did the snowman suddenly smile? He could see the snowblower coming.”
    camera: Slow zoom-in. Suburban holiday ambiance.
    audio: Dark holiday music, wind, whirring engine, rimshot echo.

  - scene: Mario Look-Alike Vlog
    description: |
      Dirty city plumber outside “Mario and Brothers Plumbers” office delivers joke: “What do you call an Italian hooker? A pasta-tute.” Grim urban lighting and ambient city noise.
    camera: Shaky handheld vlog style.
    audio: Sirens, game sound mix, early morning traffic.

  - scene: Depressed Donkey Open Mic
    description: |
      Gray anthropomorphic donkey mutters, “Show me the honey,” to a silent crowd. Neon “Open Mic” sign flickers. He lowers his head as one slow rimshot plays.
    camera: Static front-facing camcorder angle.
    audio: Fan hum, glass clink, bad fluorescent buzz, faint cough.

  - scene: Yeti Cold Punchline
    description: |
      Large white Yeti with scarf and glasses sips from thermos and says: “What’s the difference between a snowman and a snow woman? Snowballs.”
    camera: Tripod static. Gentle zoom-in during line.
    audio: Wind gust, distant wolf howl, slow rimshot through trees.

model_behavior_notes: |
  - Ambient audio layering helped mood immensely.
  - Comic timing preserved even in low-light or surreal settings.
  - Flow handled snow/fur/wind details consistently well.
  - High creative potential for oddball late-night series concepts.
  
### Space Cowboy: The Joker (RAG)
source: User Provided, inspired by Steve Miller Band's "The Joker"
version: v1.0.0
tags: [Google Flow, Sci-Fi, POV, Veo3, Space Cowboy, Music Video]
status: ✅ Verified Working
style: Handheld vlog, selfie-style, cinematic sci-fi
tone: Calm, cool, Southern charm
notes: |
  A series of short clips designed to visually interpret the lyrics of Steve Miller Band's "The Joker." Each prompt is a standalone segment intended to be stitched together into a short music video. The user confirmed these were used to make two shorts.

prompt_set:
  - scene: Space Cowboy
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet. He is on the dusty, gray surface of the moon, gripping a selfie stick. The brilliant blue and white swirl of Earth hangs in the stark blackness of space behind him. The footage drifts slightly with the low gravity as he floats. The only sound is the faint, muffled hum of his suit's life support and his own breathing. The astronaut looks directly into the camera, and he says in a calm, 30-something Southern drawl, "Some people call me the space cowboy. Some call me the gangster of love."

  - scene: Maurice
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet. He is on the dusty, gray surface of the moon, gripping a selfie stick. The brilliant blue and white swirl of Earth hangs in the stark blackness of space behind him. The footage drifts slightly with the low gravity as he floats. The only sound is the faint, muffled hum of his suit's life support and his own breathing. The astronaut looks directly into the camera, and he says in a calm, 30-something Southern drawl, "Some people call me Maurice... 'cause I speak of the pompatus of love."

  - scene: Right Here at Home
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet. He is on the dusty, gray surface of the moon, gripping a selfie stick. The brilliant blue and white swirl of Earth hangs in the stark blackness of space behind him. The footage drifts slightly with the low gravity as he floats. The only sound is the faint, muffled hum of his suit's life support and his own breathing. The astronaut looks directly into the camera, and he says in a calm, 30-something Southern drawl, "People talk about me, baby. Say I'm doin' you wrong. Well, don't you worry... 'cause I'm right here at home."

  - scene: Picker, Grinner, Lover, Sinner
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet. He is on the dusty, gray surface of the moon, gripping a selfie stick. The brilliant blue and white swirl of Earth hangs in the stark blackness of space behind him. The footage drifts slightly with the low gravity as he floats. The only sound is the faint, muffled hum of his suit's life support and his own breathing. The astronaut looks directly into the camera, and he says in a calm, 30-something Southern drawl, "'Cause I'm a picker, I'm a grinner, I'm a lover, and I'm a sinner. I play my music in the sun."

  - scene: Joker, Smoker, Midnight Toker
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet. He is on the dusty, gray surface of the moon, gripping a selfie stick. The brilliant blue and white swirl of Earth hangs in the stark blackness of space behind him. The footage drifts slightly with the low gravity as he floats. The only sound is the faint, muffled hum of his suit's life support and his own breathing. The astronaut looks directly into the camera, and he says in a calm, 30-something Southern drawl, "I'm a joker, I'm a smoker, I'm a midnight toker... I get my lovin' on the run."

  - scene: Love Your Peaches
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet. He is on the dusty, gray surface of the moon, gripping a selfie stick. The brilliant blue and white swirl of Earth hangs in the stark blackness of space behind him. The footage drifts slightly with the low gravity as he floats. The only sound is the faint, muffled hum of his suit's life support and his own breathing. The astronaut looks directly into the camera, gives a slow wink, and he says in a calm, 30-something Southern drawl, "I really love your peaches, wanna shake your tree. Ooh-wee baby... subscribe if you wanna see."

***

### Space Cowboy: Tripping Balls (RAG)
source: User Provided
version: v1.0.0
tags: [Google Flow, Sci-Fi, POV, Veo3, Space Cowboy, Dark Comedy, Experimental]
status: 🧪 Experimental
style: Handheld vlog, erratic, unstable camera
tone: Disoriented, slurred, comedic, absurd
notes: |
  An experimental, darker comedy take on the Space Cowboy character, portraying him as intoxicated or disoriented on the moon. Intended for standalone comedic shorts.

prompt_set:
  - scene: Tripping and Itchy
    description: |
      Generate a handheld POV selfie-style video of a cowboy in a dusty, scuffed-up spacesuit, stumbling and swaying erratically on the moon's surface as if drunk. The Earth hangs brightly in the black, star-filled sky behind him. The cowboy grips a selfie stick with a gloved hand, the camera view lurching unsteadily with each low-gravity stumble. The scene is lit by the harsh, direct sun, creating sharp, dark shadows that dance with his clumsy movements. You can hear the muffled, distorted sound of his breathing inside the helmet, mixed with the low electronic hum of the suit's life support. The cowboy looks directly into the camera, his head tilting loosely, and he slurs, "I'm tripping balls right now, and the spacesuit is very itchy."

  - scene: Pee-Bird Joke
    description: |
      Generate a handheld POV selfie-style video of a disheveled cowboy in a spacesuit, weaving unsteadily on the surface of the moon as if drunk. His movements are clumsy and exaggerated in the low gravity. The Earth is a brilliant blue and white sphere in the black sky overhead. The cowboy grips a selfie stick, the camera shaking and tilting with his erratic gestures. The scene is lit by the harsh, direct sunlight, casting long, sharp shadows that wobble as he sways. You can hear muffled, slurred breathing from inside the helmet. The cowboy leans conspiratorially towards the camera, and he says, "Remember everyone, even if your pee-bird isn't 12 inches long, it can still smell like a foot!"
	  
### Space Cowboy & The Annoying Neighbor (RAG)
source: User Provided
version: v1.0.0
tags: [Google Flow, Sci-Fi, POV, Veo3, Space Cowboy, Paul the Alien, Comedy, Crossover]
status: ✅ Verified Working
style: Handheld vlog, selfie-style, cinematic sci-fi
tone: Calm, deadpan, relatable humor, absurd
notes: |
  A multi-clip crossover event featuring the Space Cowboy and Paul the Alien. The humor comes from the juxtaposition of an otherworldly setting (the moon) with a mundane, relatable problem (an annoying neighbor).

prompt_set:
  - scene: The Setup
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet. He is on the dusty, gray surface of the moon, gripping a selfie stick. The brilliant blue and white swirl of Earth hangs in the stark blackness of space behind him. The footage drifts slightly with the low gravity. The only sound is the faint, muffled hum of his suit's life support. The astronaut looks directly into the camera, and he says in a calm, 30-something Southern drawl, 'Y'know, you come all the way out here for some peace and quiet...'
  - scene: The Interruption
    description: |
      Generate a handheld POV selfie-style video of a male astronaut in a classic white spacesuit, wearing a weathered, camouflage cowboy hat over his helmet, on the dusty, gray surface of the moon. He grips a selfie stick, with the Earth visible behind him. The footage drifts slightly in the low gravity. The astronaut pauses, hearing a faint, annoyed voice off-camera. He slowly turns his head, the camera perspective shifting with him to look towards the source of the sound. You can hear the muffled hum of his life support and a distant, complaining voice.
  - scene: The Reveal (Paul's Vlog)
    description: |
      Generate a video from the Space Cowboy's handheld POV. The perspective is now looking at a realistic gray alien with large, black, almond-shaped eyes who is also gripping a selfie stick with its three-fingered hand a few yards away on the moon's surface. The alien is completely engrossed in its own recording. The gray alien looks directly into his own camera, not the Cowboy's, and says in an annoyed, Midwestern 20-something voice, 'I'm just saying, the other Paul from Ohio gets all the good abduction assignments. It's blatant favoritism, and command won't do a thing about it.'
  - scene: The Punchline
    description: |
      Generate a handheld POV selfie-style video of the male astronaut in a classic white spacesuit and camouflage cowboy hat, now looking back into his own camera with a deadpan expression. The gray alien can be seen slightly out of focus in the background, still muttering to his own selfie stick. The astronaut waits a beat, then he says in a calm, 30-something Southern drawl, '...but the neighbors are just everywhere these days. Be sure to subscribe.' He then gives a slow, deliberate thumbs-up.

### Bigfoot Reveal: Paul in a Suit (RAG)
source: User Provided
version: v1.0.0
tags: [Google Flow, Sci-Fi, POV, Veo3, Bigfoot, Paul the Alien, Comedy, Twist, Reveal]
status: ✅ Verified Working
style: Handheld vlog, selfie-style, mystery, reveal
tone: Mysterious, conspiratorial, deadpan, absurd
notes: |
  A two-clip video that plays on cryptid tropes before revealing a sci-fi twist. This is a strong example of the "Satirical Escalation" model, building viewer expectation and then subverting it for comedic effect. Confirmed by user to be performing well.

prompt_set:
  - scene: The Secret
    description: |
      Generate a handheld POV selfie-style video of a large, hairy, Bigfoot-like, bipedal creature with curious, intelligent eyes, gripping a selfie stick with his large, four-fingered hand in a dense forest. The light is dim, filtered through a thick canopy of leaves. The Bigfoot-like creature grips the selfie stick, holding it at arm’s length for a realistic handheld vlog shot. The footage shakes gently with each heavy step on the forest floor. You can hear the sounds of wind in the trees, leaves crunching underfoot, and the creature's heavy breathing. The Bigfoot-like creature stops, leans in slightly, looks directly into the camera, and in a 30-something Midwestern voice, he says, "Want to see my secret?"
  - scene: The Reveal
    description: |
      Generate a handheld POV selfie-style video of the large, hairy, Bigfoot-like creature standing in the same dense forest. In a surprising and fluid motion, the creature reaches up and lifts its entire head off its shoulders, revealing it to be a mask and costume. Underneath, a realistic gray alien with large black eyes and smooth gray skin is controlling the suit. The alien, Paul, looks directly into the camera with a deadpan expression and in a 30-something Midwestern voice, he says, "Crazy, right? Be sure to subscribe for more." You can hear a faint sound of a zipper or a soft 'pop' as the head comes off, followed by the continued ambient sounds of the forest wind and rustling leaves.
  
---
---

#### 🎧 Whisper.ai: Transcribing Audio & Video (RAG) (V0.0.0)

**Purpose:** Primary technical reference and how-to guide for using the Whisper AI transcription software to convert audio/video files into text.

### **Installation & Prerequisites**
* **Software:** Whisper is a Python package.
* **Prerequisites:** You must have **Python 3.8+**, **pip** (Python's package manager), and **FFmpeg** installed.
* **Installation Method (Recommended):**
    * Use the `pip` command to install Whisper: `pip install openai-whisper`.
* **FFmpeg Installation:** The easiest way to install FFmpeg on Windows 10/11 is with `winget` using the command `winget install "FFmpeg (Essentials Build)"`.

### **Core Usage & Commands**
* **Basic Command:** The most common way to use Whisper is from the command line: `whisper [input_file] --model [model_name]`.
* **Input File:** This is the path to your audio or video file (e.g., `.mp3`, `.mp4`).
* **Model Name:** The `small` model is fast and accurate for most needs, but you can use `base`, `medium`, or `large` for higher accuracy.
* **Force with Python:** If the `whisper` command doesn’t work, you can use `python -m whisper` as a workaround: `python -m whisper [input_file] --model [model_name]`.
* **Output:** The tool transcribes audio and creates multiple output files in the same folder as the input file:
    * `.txt` (raw text transcript)
    * `.srt` and `.vtt` (subtitle files)
    * `.json` (full data with timestamps)
* **Custom Output Folder:** You can specify a different output folder with the `--output_dir` flag: `whisper [input_file] --output_dir "C:\Your\Folder"`.

### **Troubleshooting**
| **Issue** | **Cause** | **Solution** |
| :--- | :--- | :--- |
| `'ffmpeg' is not recognized` | FFmpeg is not installed or not in your system's PATH. | Use `winget install "FFmpeg (Essentials Build)"` or manually add the FFmpeg `bin` folder to your PATH. |
| `'whisper' is not recognized` | The Python `Scripts` folder is not in your system's PATH. | Add `C:\Users\[Your_Name]\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.12_qbz5n2kfra8p0\LocalCache\local-packages\Python312\Scripts` to your user PATH variable. |
| `RuntimeError: Failed to load audio` | The file path contains spaces, which confuses the command line. | **Always** enclose the full file path in double quotes, like `"D:\My Folder\My File.mp3"`. |
| `Error opening input: No such file or directory` | The command line could not find the file, often due to spaces or a typo in the file path. | Re-verify the file path and use double quotes around the full path. |
| No output files are created after a successful run | The command may not have completed, or the output was saved to a different location. | Wait for the command prompt to return, and use the `--output_dir` flag to force an output folder. |

### **Best Practices & Notes**
* **GPU Acceleration:** Whisper can run much faster on a desktop with an NVIDIA GPU with CUDA enabled.
* **File Paths:** Always use double quotes for file paths that contain spaces to prevent errors.
* **GUI Tools:** For easier, non-command-line use, graphical user interface (GUI) tools are available. The `Whisper WebUI` is recommended.

---
---
### 🎵 AudioCraft & MusicGen System (RAG) (v0.0.1)

**Purpose:** Primary technical reference and how-to guide for using the AudioCraft deep learning library, with a focus on its text-to-music model, MusicGen. This document also includes specific troubleshooting and hardware limitations for the AI Rig.

---

### **1. System Overview**

AudioCraft is a PyTorch library developed by Meta Research for audio generation. It provides the necessary code for both training and using state-of-the-art generative AI models to produce high-quality audio.

The library includes several key models:
* **MusicGen:** A controllable model for generating music from text descriptions.
* **AudioGen:** A model for generating sound effects and audio from text.
* **EnCodec:** A high-fidelity neural audio codec.
* **Multi Band Diffusion (MBD):** An EnCodec-compatible decoder that uses diffusion technology.
* **MAGNeT:** A non-autoregressive model for fast text-to-music and text-to-sound generation.
* **AudioSeal:** A tool for audio watermarking.
* **JASCO:** A model that generates music conditioned on chords, melodies, and drum tracks.

---

### **2. Installation Guide**

Proper installation requires specific versions of Python and PyTorch, along with the FFmpeg utility.

#### **Prerequisites**
* **Python:** Version **3.9** is required.
* **PyTorch:** Version **2.1.0** is required. It's crucial to install this **before** other packages, especially if you need GPU (CUDA) support.
* **FFmpeg:** This utility is recommended for handling audio files.

#### **Step-by-Step Installation**
1.  **(Optional) Install PyTorch:** If you don't have the correct version, install it first. Ensure you select the version compatible with your GPU's CUDA toolkit.
    ```shell
    # Run this only if you don't have PyTorch 2.1.0 installed
    python -m pip install 'torch==2.1.0'
    ```
2.  **Install AudioCraft:** For local use and training, it's mandatory to clone the repository and install it in editable mode.
    ```shell
    # Clone the repository from GitHub (if you haven't already)
    # git clone [https://github.com/facebookresearch/audiocraft.git](https://github.com/facebookresearch/audiocraft.git)
    # cd audiocraft

    # Install the library in editable mode
    python -m pip install -e .
    ```
3.  **Install FFmpeg:**
    ```bash
    # For Debian/Ubuntu systems
    sudo apt-get install ffmpeg

    # For Anaconda/Miniconda environments
    conda install "ffmpeg<5" -c conda-forge
    ```

---

### **3. Practical Usage & Generation Guide**

This section covers the specific models, decoders, and parameters available within the MusicGen Gradio UI.

#### **Available Models**
* **facebook/musicgen-small:** A 300M parameter model.
* **facebook/musicgen-medium:** A 1.5B parameter model.
* **facebook/musicgen-large:** A 3.3B parameter model.
* **facebook/musicgen-melody:** A model conditioned on both text and a melody.
* **facebook/musicgen-stereo-***: Models fine-tuned for stereo audio.

#### **Decoder Options**
* **Default:** A GAN-based compression model. It's fast but can have artifacts.
* **MultiBand_Diffusion:** Improves audio quality but is slower and more computationally expensive.

#### **Key Generation Parameters**
* **Duration:** The desired length of the audio clip.
* **Top-k, Top-p, Temperature:** Parameters that control randomness and creativity.
* **Classifier Free Guidance:** Controls how closely the model adheres to the prompt.

#### **Prompting Best Practices & Tips**
* The model can generate up to **30 seconds** of audio in a single pass.
* Prompts work best with details on instruments and use case.
* **WARNING:** Long durations take significant time and may lose consistency.

---

### **4. Troubleshooting & Hardware Limitations (AI Rig)**

This section is based on verified testing with the AI Rig's NVIDIA GeForce RTX 3060 (12GB) GPU.

#### **Core Issue Diagnosis: CUDA OutOfMemoryError**
The primary failure mode is a `torch.cuda.OutOfMemoryError`. This occurs when the combined VRAM requirement of the loaded model and decoder exceeds the GPU's 12GB capacity.
* **Symptom:** The command prompt throws a `CUDA out of memory` error, and the Gradio UI shows "Error."
* **Verification:** Windows Task Manager will show "Dedicated GPU memory" is maxed out and "Shared GPU memory" is in use.

#### **Hardware Resource Analysis**
* **Phase 1 (Prompt Processing):** A brief, intense spike in **GPU Core** usage.
* **Phase 2 (Audio Creation):** A sustained period of high **CPU** usage while GPU cores are idle. The model data remains in GPU VRAM.

#### **✅ Stable Configurations & Rules (12GB VRAM)**
| Main Model | Decoder | Result & Notes |
| :--- | :--- | :--- |
| Any (`small`, `medium`, `large`) | `Default` | ✅ **Stable.** The fastest and most reliable option. |
| `small` | `MultiBand_Diffusion`| ⚠️ **Unstable.** Pushes VRAM to its absolute limit (~11.5GB) and will crash with longer durations. **Not recommended.** |
| `medium` or `large` | `MultiBand_Diffusion` | ❌ **Guaranteed Crash.** Requires more than 12GB of VRAM. |

---

### **5. Usage & Key Information**

#### **API and Training Documentation**
* The project provides official **API documentation** for more advanced use cases.
* Detailed instructions for training your own models are available in the **AudioCraft training documentation**.

#### **Model Storage Location**
* By default, models are downloaded and cached by Hugging Face.
* You can change the cache location by setting the `AUDIOCRAFT_CACHE_DIR` environment variable.
* For models that rely on Demucs (like `musicgen-melody`), the download location is managed by Torch Hub.

---

### **6. Project Information**

#### **Contribution and Development**
* The project is primarily an implementation of a research paper, so pull requests for new features are not commonly accepted.
* Pull requests for **bug fixes are welcome**.
* Contributors must sign a **Contributor License Agreement (CLA)**.
* Bugs are tracked using GitHub Issues.

#### **Licensing**
* The **source code** is released under the **MIT license**.
* The pre-trained **model weights** are released under the **CC-BY-NC 4.0 license** (non-commercial use).

#### **Code of Conduct**
* The project has adopted the Contributor Covenant as its code of conduct.
* Instances of abuse can be reported to the project team at `opensource-conduct@fb.com`.

---

### **7. Notable Version History**

* **[1.4.0a2] - Jan 2025:** Added training and inference code for JASCO.
* **[1.3.0] - May 2024:** Added the MAGNeT model.
* **[1.2.0] - Jan 2024:** Added support for stereo models.
* **[1.1.0] - Nov 2023:** Introduced several backward-incompatible changes.
* **[1.0.0] - Sep 2023:** Major revision that added the initial training code.
* **[0.0.1] - Jun 2023:** Initial public release with model evaluation code only.

---
---

#### Lightgun & Emulation Tools (RAG) (v0.0.0)

## 🧠 Sinden Lightgun Overview

**Purpose:** The Sinden Lightgun is a modern lightgun that works directly with LCD television screens. It uses a camera to read a software-generated border on the screen to determine aiming, eliminating the need for traditional sensor bars.

**Compatibility:**
* Windows PCs
* Raspberry Pi single-board computers (with BareBones image provided)
* Linux (compatibility added to Batocera)
* Original PlayStation 2 (with proper adapters)

## 🛠️ Sinden Software

**Purpose:** This program sits between the lightgun and the game, handling aim identification, button assignments, and drawing the necessary border.

**Installation (Windows Focus):**
1.  Download the latest software package from the Sinden Website or Discord server.
2.  Extract the contents with WinRAR, 7-Zip, or your chosen compression software.
3.  Add antivirus exemptions for both the Sinden software installation folder and game ROMs folders.

**Driver Installation (Windows Specific):**
* **Disable Driver Signature Enforcement:**
    * For Windows 8/8.1, access "Change advanced startup options" from the Start menu, then "Troubleshoot" > "Advanced Options" > "Startup Settings" > "Restart" and press `7` or `F7`.
    * For Windows 7/8/8.1, navigate to Device Manager, right-click "SindenLightgun", and select "Update Driver".

**Windows Settings Optimizations:**
* **Camera Permissions:** Ensure the Sinden Lightgun® app has camera permissions. Check `Start menu > Settings > Privacy > Camera`.
* **Mouse Settings:** Set cursor speed to maximum in mouse settings (`Settings > Devices > Mouse > Additional mouse options`). Turn off "Enhanced pointer precision" if enabled.
* **Windows Scaling:** Set Windows Scaling to 100% to prevent aim inaccuracies and crosshair movement limitations.
* **Bluetooth:** Bluetooth can cause issues; it's recommended to turn off Bluetooth if experiencing problems.
* **USB Power Settings:** Disable "USB selective suspend setting" in Control Panel's Advanced Power Settings to prevent gun issues when the computer has been in sleep mode. Also, uncheck "Allow the computer to turn off this device to save power" for USB devices in Device Manager.

**Initial Configuration & Usage:**
1.  Connect your Sinden Lightgun to a USB port (preferably directly to a motherboard USB port, avoiding hubs).
2.  Open the `Lightgun.exe` application.
3.  Agree to the licensing terms and conditions on the "Home" tab.
4.  Go to the "Select Lightgun" tab and select your lightgun. Click "Save".
5.  On the "Home" tab, click "Start".
6.  Press `ALT+B` to toggle the border on. The border is needed at all times for correct aiming.
7.  Aim at the screen. You should see a blue rectangle in "Raw Camera" and "Processed Image" windows, and the mouse cursor should follow the gun.

**Dual Gun Setup:**
* **Sinden Software v2.07:** Allows you to configure and run two lightguns in the same software instance.
* **Older Releases (v1.07/v1.08):** Requires duplicating the Sinden software folder and running the program twice, once from each folder.
* **Best Practices:**
    * Use two new Sinden software folders (don't copy a configured folder).
    * Only have one lightgun plugged in at a time during initial configuration.
    * Plug guns into different USB buses (e.g., front vs. rear USB ports).
    * Avoid USB hubs; if a hub must be used, only one gun should be plugged into it with no other devices.
    * For Player 2, use different button assignments (especially for start and coin buttons).
* **Same ID/Camera ID Guns:** Sinden software v2.07 supports running both guns even if they have the same Camera ID. For older versions, you might need to reflash firmware to change the ID.

**Linux/Unix Setup:**
* **Driver:** Primarily a Microsoft .NET portable executable (`LightgunMono.exe`). Requires a .NET runtime environment and specific software libraries (libCameraInterface.so, libSdlInterface.so).
* **Steps:** Install .NET, install software libraries, set up the Sinden driver to appear as a mouse or joystick, calibrate, set up a screen border, and launch games with correct options.

**Multi-Monitor Configuration:**
* Due to a Windows Update, the lightgun currently works only on the monitor chosen as the main display in Windows display settings.
* If experiencing issues, turn off your secondary monitor.

**Shotgun (GRS Sinden Target Pro Shotgun):**
* **Hardware:** Same as a normal recoil Sinden Lightgun but with different firmware for Arcade1Up Big Buck Hunter cabinets.
* **Recoil:** Disabled by standard, push DPad up once for trigger recoil, push DPad up a second time for recoil on pump action.
* **Firmware:** May need to change shotgun settings in Windows Sinden software. Firmware updates can be done in the Sinden software.
* **Camera Name:** Default is "SindenGUN1" for Player 1. If configuring as Player 2, update camera name to "SindenGUN2" using a simple Windows app.
* **Compatibility:** Support added to Windows, Linux, and Batocera Sinden software. Older versions may require updates.

**Troubleshooting (General Sinden):**
* **Jitter:** Small amounts are normal. Excessive jitter can be caused by not displaying the border, room lighting, standing too close to the TV, a dim monitor, or suboptimal camera settings. Disable "Anti jitter" option.
* **Lightgun Not Responding:** Restart the gun in the software, unplug and replug it, or check Windows camera permissions.
* **Unhandled Exception Errors:** Can be caused by power save options. Disable power save in BIOS and Windows system settings (e.g., "USB selective suspend setting" in Advanced Power Settings). Bluetooth interference is also a known cause.

## 🕹️ TeknoParrot

**Purpose:** TeknoParrot is a software suite designed to allow users to play PC-based arcade games on their own computer hardware. It acts as a loader and wrapper, providing compatibility for various arcade titles.

**Core Components & Development:**
* **TeknoParrotUI:** This is the main graphical user interface written in C# (WPF), providing an easy way to manage and launch games.
* **TeknoParrot (Core):** The primary repository containing the loader and wrapper functionalities.
* **OpenParrot:** A C++ project specifically for emulating RingEdge/RingEdge2/RingWide arcade hardware.
* **eaEmu:** A wrapper designed for various EA Arcade titles, including the Need For Speed series and Project CARS.
* **UnityParrot:** A wrapper specifically for arcade games developed with the Unity Engine.
* **TeknoMW3:** An older, dedicated wrapper for the PC version of Modern Warfare 3.

**Key Features:**
* **Compatibility:** TeknoParrot supports a wide range of PC-based arcade games. The official TeknoParrot wiki provides a detailed compatibility list. Some games may require specific versions of TeknoParrot or particular game files for optimal performance.
* **Input Support:** Offers comprehensive support for various control inputs, including keyboards, mice, gamepads, steering wheels, and joysticks.
* **Configuration:** Allows users to configure controls and other settings through the in-game UI (accessed by pressing `Tab`).
* **Community-Driven:** Open-source projects hosted on GitHub.

**Installation & Getting Started (Windows Focus):**
1.  **Download:** Obtain the main TeknoParrot UI and necessary game launchers/wrappers from the downloads section of the TeknoParrot wiki. Ensure you also download required redistributables like Visual C++ and DirectX.
2.  **Extract:** Extract the downloaded `.zip` file into a dedicated folder (e.g., `C:\TeknoParrot`).
3.  **Launch UI:** Run `TeknoParrotUi.exe`.
4.  **Set Game Path:** Point TeknoParrot to your game files.
5.  **Configure Controls:** Set up your desired control inputs.
6.  **Launch Game:** Start the game through the UI.

**Game File Best Practices:**
* It's crucial to use original, unaltered game files (dumps without hacked/altered files like `jconfig`) for proper functioning.

**Troubleshooting:**
* **Sinden Lightgun Issues:** Re-select the lightgun in TeknoParrot's controller settings after updates or port changes.
* **Fullscreen Problems:** Can be linked to monitor refresh rates (e.g., 144Hz monitors might need to be reduced to 60Hz) or resolutions higher than the game's native resolution.
* **Antivirus:** Add antivirus exemptions for both the TeknoParrot installation and game ROMs folders due to potential false positive alerts.

## ✨ ReShade

**Purpose:** ReShade is a post-processing injector that enhances games by applying visual filters like Ambient Occlusion (SSAO), Depth of Field, and color correction. It works by intercepting rendering calls in games using DirectX 9, 10, 11, 12, OpenGL, or Vulkan graphics APIs. It's crucial for Sinden lightgun owners to display a border in games running in "Fullscreen Exclusive" mode.

**Key Features:**
* Comes with its own shading language, ReShade FX, for developing custom post-processing effects.
* The official ReShade website hosts many popular effects.
* Generally safe for online games, with no documented cases of users being banned for its use. Most competitive games will either refuse to launch or block ReShade functionality.

**Installation (Using ReShade Setup Tool - Recommended):**
* The ReShade Setup Tool simplifies installation and offers features for downloading shaders and add-ons.
* **Selecting Your Game:** Open the tool, select the game or application executable (`.exe`). Choosing the wrong executable will prevent ReShade from injecting correctly.
* **Selecting the Rendering API:** ReShade needs to know the game's rendering API (DirectX 9, DirectX 10/11/12, OpenGL, or Vulkan) for correct installation.
* **Installing Shaders:** Shaders add visual effects. They are organized into repositories like SweetFX, qUINT, and iMMERSE.
* **Installing Presets:** Presets apply predefined `.ini` configurations for visual styles. The tool installs required shaders automatically.
* **Installing Add-ons (Add-on Support Only):** Add-ons extend ReShade's capabilities via the Add-on API, offering advanced features. Review descriptions before enabling.
* **Finishing Up:** After installation, launch the game and look for the "ReShade is now installed successfully" banner. Press the default overlay key (usually `Home`) to open the ReShade interface.

**Manual Installation/Injection:**
* ReShade injects third-party effects by intercepting rendering calls.
* Manual installation involves placing specific `.dll` files (e.g., `dxgi.dll`, `d3d9.dll`, etc.) and the `ReShade-Shaders` folder into the game's root directory.
* Marty's Mods offers free (iMMERSE) and Patreon-only (iMMERSE Pro, including RTGI) shader collections.

**GUI Overview:**
* **Home Tab:** Manages the current preset, effect list, pre-processor definitions, effect parameters, reload button, and performance mode.
* **Add-ons Tab:** Helps disable, enable, or configure installed Add-ons. "Generic Depth" is included by default for calculating depth and normal buffers.
* **Settings Tab:** Allows tweaking ReShade settings like shader directories, menu access keys, FPS meter configurations, or theme settings.
* **Log Tab:** A key tool for monitoring ReShade's operations and troubleshooting. It provides a detailed log of activities (warnings are yellow, errors are red). Logs are cleaned upon leaving and restarting the game.
* **About Tab:** Acknowledges and recognizes the authors of ReShade and its dependencies, as well as showing the current version.
* **Statistics Tab:** A tool for tracking and improving ReShade's performance.

**Depth Buffer Management:**
* **Concept:** The depth buffer is a single-channel image where each pixel stores its distance from the camera, essential for most 3D effects like Ambient Occlusion and Depth of Field.
* **Viewing:** Enable the "DisplayDepth" shader (included with standard ReShade installations).
* **Fixing Issues:**
    * Disable MSAA and SSAA antialiasing in game graphics settings, as they can erase depth-buffer information.
    * Adjust "Edit Global Preprocessor Definitions" on the Home tab. Common settings to toggle are `RESHADE_DEPTH_INPUT_IS_UPSIDE_DOWN` (for upside-down images) or `RESHADE_DEPTH_INPUT_IS_REVERSED` (when normals appear but depth image is missing).
    * `RESHADE_DEPTH_INPUT_IS_LOGARITHMIC` is used for games with "waves" or "stripes" in the depth buffer, but it can lose precision.
    * Experiment with depth buffer candidates in the API tab.
    * **Advanced Settings:** `RESHADE_DEPTH_INPUT_X_SCALE`, `_Y_SCALE` (change buffer size), `RESHADE_DEPTH_LINEARIZATION_FAR_PLANE` (how far "infinite" is defined), `RESHADE_DEPTH_MULTIPLIER` (multiplies far plane for visualization) can be adjusted for fine-tuning, especially for old games or emulators.

**Uninstallation:**
* **ReShade Setup Tool:** Open the tool, select the game, ReShade will pre-select the API, then choose "Uninstall ReShade and effects".
* **Manual Uninstallation:** Sometimes necessary if the setup tool fails.
    * Navigate to your game or application's root folder where the primary executable is.
    * Delete the following files (if applicable): `dxgi.dll`, `d3d9.dll`, `d3d10.dll`, `d3d11.dll`, `d3d12.dll` (these are ReShade binaries for different DirectX versions), `ReShade-Shaders` folder, `ReShade.ini`, and `ReShade.log`.

---
---

### 🔥 Texas Commercial Fire Detection RAG (v0.0.0)

## 📍 AuthorityAndJurisdiction

* **Primary Enforcement**: City of Houston Fire Marshal (HFD), Harris County Fire Marshal
* **Governing Code**: 2021 International Fire Code (IFC) with Houston amendments
* **State-Level Oversight**: Texas Department of Insurance (TDI) via Chapter 6002
* **Mandates**:
    * Fire alarm systems for commercial buildings are required based on occupancy type and square footage
    * Permits required for installation/modification
    * Plans must be stamped by a licensed Planning Superintendent (NICET Level III recommended)

### **Additional Details from IFC 2015:**

* **Definitions**:
    * **Authority Having Jurisdiction (AHJ)**: The organization, office, or individual responsible for enforcing the requirements of a code or standard, or for approving equipment, materials, an installation, or a procedure.
    * **Fire Code Official**: The chief of the fire department or other designated authority charged with the enforcement of the code.
    * **Occupancy Classification**: Detailed definitions for various occupancy types (e.g., Assembly Group A, Business Group B, Educational Group E, Factory Group F, High-Hazard Group H, Institutional Group I, Mercantile Group M, Residential Group R, Storage Group S, Utility and Miscellaneous Group U).
    * **Existing Building**: A building or structure that was legally occupied or for which a certificate of occupancy has been issued.
    * **Imminent Danger**: A condition likely to cause death, serious bodily harm, serious property damage, or an unreasonable hazard to public safety.
* **Permits (Expanded)**: Permits are required for operations such as blasting, handling flammable liquids, or operating certain facilities, not just installations/modifications.
* **Inspections (Scope)**: The fire code official is authorized to inspect any building or premises for fire hazards, including new construction and existing structures.
* **Orders and Notices**: Fire code officials issue written orders specifying violations and required corrective actions with time limits.
* **Appeals Process**: Individuals served with an order can appeal to a board of appeals, which can modify or reverse decisions.
* **Emergency Measures**: In cases of imminent danger, the fire code official can order immediate evacuation or other emergency measures without prior notice or hearing.
* **Stop Work Order**: The fire code official has authority to issue stop work orders for immediate danger or code violations.
* **Fire Department Access Roads**: Specifies requirements for width, surface, load-bearing capacity, and turning radius.
* **Key Boxes**: Where access is restricted, key boxes (e.g., Knox Box) containing keys to gates, doors, or elevators must be provided in an approved location.
* **Protection of Fire Protection Equipment**: Fire protection equipment shall be protected from accidental damage (e.g., with bollards).
* **Address Identification**: Approved address numbers or building identification must be plainly legible and visible from the street/access road, contrast with background, and be at least 6 inches (152 mm) high with a minimum stroke width of 0.5 inch (12.7 mm).

---

## 📘 CodesAndStandards

* **NFPA 72**: National Fire Alarm and Signaling Code (2022)
    * Governs system design, notification appliances, testing, and documentation
* **NEC**: National Electrical Code — wiring and power supply
* **IFC 2021**: Local modifications apply (e.g., occupancy thresholds for alarm requirements)
* **Texas Insurance Code Chapter 6002**
    * Regulates firm/technician licensing, monitoring standards, equipment listing

### **Additional Details from IFC 2015:**

* **Referenced Standards**: The IFC 2015 incorporates specific editions of other standards (e.g., NFPA, UL, ASTM) by reference, making them part of the code. Designers must verify the precise edition adopted by the local AHJ.
* **"Most Restrictive" Rule**: Where conflicting provisions exist between different code sections or adopted standards, the most restrictive requirement shall govern.
* **Appendices**: Code documents often include appendices with specific calculation methods, procedural guidelines, or design criteria not in the main body. Reviewing adopted appendices of a specific AHJ is crucial.

---

## 🛠️ DesignPrinciples

* Systems must:
    * Be designed by a licensed superintendent using NFPA 72, Chapter 17
    * Include initiation (smoke, heat), notification (horns, strobes), control (panels), and supervision (power, comms)
    * Support zone/point ID for maintenance and isolation
* Beam detectors common for large spaces (e.g., warehouses >10k sq. ft.)
* Manual pull stations must be located on each floor, near exits, within required travel distance (typically 200 ft max)

### **Additional Details from IFC 2015:**

* **Automatic Smoke Detection Placement**: Automatic smoke detectors are specifically required in sleeping areas, corridors serving sleeping units, elevator lobbies, and other specific locations, especially where automatic sprinkler systems are not installed throughout.
* **Fire-Resistance-Rated Construction**: Details requirements for fire walls, fire barriers, fire partitions, and smoke barriers, including minimum fire-resistance ratings for various elements.
* **Opening Protectives**: Specifies requirements for fire doors and fire windows, their ratings, closing devices, and self-latching mechanisms.
* **Ducts and Air Transfer Openings**: Details how ducts and air transfer openings penetrating fire-resistance-rated assemblies must be protected with fire dampers or combination fire/smoke dampers.

---

## 🔔 DeviceTypesAndPlacement

* **Smoke Detectors**: Area coverage per NFPA 72 spacing charts (standard ~30 ft spacing)
* **Beam Detectors**: Used in open, high-ceiling spaces
* **Manual Pull Stations**: Required near exits; usually 5 ft AFF (above finished floor)
* **Notification Appliances**:
    * Strobes: visual alarms per ADA (candela rated)
    * Horns: audio alarms at 15 dB above ambient
* **Control Panels**: Must include battery backup, supervision circuits, and annunciation

### **Additional Details from IFC 2015:**

* **Manual Fire Alarm Boxes (Pull Stations - Exact Distances)**: Must be located within 5 feet (1524 mm) of the entrance to each exit and in the natural path of egress travel. A maximum travel distance of 200 feet (61 m) to a manual fire alarm box is specified.
* **Audible and Visible Alarms**: Required to be provided in accordance with NFPA 72, with audible alarms providing a distinctive three-pulse temporal pattern.
* **Exit Signs**: Must be illuminated, readily visible, and have "EXIT" letters at least 6 inches (152 mm) high with a minimum stroke width of 3/4 inch (19.1 mm).
* **Emergency Lighting**: Emergency lighting facilities shall provide illumination for not less than 90 minutes upon failure of normal lighting.

---

## 📡 MonitoringRequirements

* Required for:
    * All systems covering sprinkler supervision, water flow, or critical life safety
* Central station must be UL-listed or equivalent under §6002.158
* Signals to include:
    * Alarm (fire)
    * Supervisory (e.g., valve tamper, low air pressure)
    * Trouble (e.g., wiring fault, panel issue)
* Must be tested annually and documented in logs

### **Additional Details from IFC 2015:**

* **Supervising Station (Definition)**: A facility that receives signals from a protected premise and retransmits them to the fire department or other emergency services.
* **Monitoring Mandate**: Fire alarm systems are required to be monitored by an approved supervising station in accordance with NFPA 72, and the supervising station shall be a UL-listed central station or equivalent.
* **Supervisory Signals (Conditions)**: Specific details on conditions generating supervisory signals, such as abnormal conditions of fire suppression systems (e.g., valve tamper switches, low air pressure in dry pipe systems).
* **Annunciation (Details)**: Requirements for annunciation, including graphical annunciation where required, to clearly indicate the location of initiating device activation.

---

## 🧪 TestingInspectionMaintenance

* **NFPA 72 Chapter 14** governs frequency:
    * Annual: full functional test
    * Quarterly: circuits, power, backup
    * Sensitivity: 2-year or per mfr specs
* **Houston Compliance**:
    * Must use licensed firms for inspection
    * Submit inspection/test logs upon request
    * HFD or 3rd-party inspector may audit high-occupancy structures

### **Additional Details from IFC 2015:**

* **Maintenance of Systems**: All fire protection systems, including fire alarm systems, shall be continuously maintained in an operative condition at all times in accordance with the original design and applicable standards.
* **Removal of or Tampering**: It is unlawful to disable or alter any fire protection system without approval from the fire code official.
* **Signs for Out-of-Service Systems**: Where a fire protection system is shut down, a sign indicating "FIRE SYSTEM OUT OF SERVICE" shall be posted at the fire department connection, system control valve, and fire alarm control unit.
* **Fire Alarm System during Construction/Alteration**: Where an existing building is undergoing alteration or addition and has a fire alarm system, the system shall remain in service, or an approved temporary fire alarm system shall be provided.
* **Maintenance of Means of Egress**: Means of egress shall be continuously maintained free from obstructions or impediments.
* **Housekeeping**: General housekeeping requirements to prevent fire hazards, such as maintaining clear aisles and proper storage of combustible waste.
* **Ignition Sources**: Prohibits open burning unless approved, and regulates heating appliances, open flames, and other ignition sources.
* **Smoking**: Regulates smoking in areas where combustible materials are stored or handled, or where smoking is deemed a hazard.
* **Maintenance of Fire Lanes**: Fire lanes must be maintained free of obstructions and clearly marked.

---

## 🧑‍🔧 LicensingAndQualifications

* **Planning Superintendent**:
    * Required to design and submit plans
    * NICET Level III or equivalent
* **Technicians**:
    * Licensed via Texas State Fire Marshal (TDI)
    * Carry pocket license during inspections
* **Firms**:
    * Must hold valid Certificate of Registration (COR)
    * Insurance, bond, and annual training compliance required

---

## 🏢 CommonScenarios

* **Warehouse (10,000–50,000 sq. ft.)**:
    * Beam detection, pull stations, strobes, monitored sprinkler supervision
* **Office Building (3+ stories)**:
    * Smoke detection in corridors, elevator lobbies, battery backup panel, emergency voice evac
* **Retail Center**:
    * Mixed-occupancy systems with tenant notification override
* **Public School (K-12)**:
    * Voice evacuation system, smoke detection in corridors/classrooms, pull stations in classrooms
* **Hospital**:
    * Zoned smoke detection, nurse station annunciation, redundant power, integrated mass notification system
* **Multifamily Mid-Rise (apartments)**:
    * Smoke in corridors, pull stations at exits, monitored sprinkler system
* **Warehouse Office Combo**:
    * Smoke detection in office area, beam detectors in warehouse, integrated system with one control panel

### **Additional Details from IFC 2015:**

* **Fire Alarm Where Required (Occupancy-Specific)**:
    * **Group A (Assembly)**: Automatic fire alarm system required for Group A-1, A-2, A-3, and A-4 occupancies with an occupant load of 300 or more.
    * **Group B (Business) & M (Mercantile)**: Required where occupant load is 500 or more, or total area is 100,000 sq ft or more.
    * **Group E (Educational)**: Required throughout buildings.
    * **Group I (Institutional)**: Required throughout buildings.
* **Safeguards During Construction and Demolition**:
    * **Required Systems**: For buildings over 40 feet (12 192 mm) or three stories, or over 15,000 sq ft (1394 m2), a standpipe system and fire department connections shall be provided.
    * **Water Supply**: A temporary or permanent water supply for fire protection must be provided before construction exceeds certain heights/stories.
    * **Egress Maintenance**: Unobstructed means of egress, stairways, and exits must be maintained during all phases.
    * **Combustible Materials**: Specific distances and conditions for safe storage of combustible materials on construction sites.
    * **Fire Extinguishers**: Portable fire extinguishers required in accessible locations for construction/demolition hazards.
* **Existing Buildings**:
    * Existing buildings must comply with code provisions specific to existing buildings; otherwise, new construction provisions apply.
    * **Change of Occupancy**: A change of occupancy to a different group/sub-group requires the building to comply with code requirements for the new occupancy.
    * **Hazardous Conditions**: Existing buildings presenting a fire hazard to occupants or adjacent property must abate such conditions.
* **Fire Hydrant Location and Identification**: Specific requirements for location and clear identification of fire hydrants.
* **Access to Building Openings**: Specific dimensions and locations for openings that provide access for fire department operations.

---

## 🤖 RAGPromptTemplates

```yaml
- prompt: "Design a compliant fire alarm system for a 20,000 sq. ft. warehouse in Harris County."
  context_tags: [Houston, IFC2021, Warehouse, BeamDetection]

- prompt: "List all required inspection intervals for a Class B commercial building in Texas."
  context_tags: [NFPA72, Testing, Texas, ClassB]

- prompt: "Check if this tenant improvement triggers a new fire alarm permit."
  context_tags: [Houston, Permitting, Modifications, IFC2021]

- prompt: "Generate fire alarm specs for a new 4-story elementary school in Houston."
  context_tags: [Houston, K-12, IFC2021, VoiceEvac]

- prompt: "Summarize hospital fire alarm requirements under NFPA 72."
  context_tags: [NFPA72, Hospital, LifeSafety]

- prompt: "Audit this inspection log for code compliance."
  context_tags: [Testing, InspectionLog, NFPA72]

- prompt: "Review fire system plan for mid-rise apartments in Harris County."
  context_tags: [Houston, Apartments, IFC2021, Multifamily]
```

## 🎥 Cinematography & Prompting Guide (RAG) (v1.0.0)
Purpose: A comprehensive glossary of cinematography terms to enhance the precision and creative control of AI video generation prompts.

Camera Shots
This category defines how much of the subject and their environment is visible in the frame.

Term: Extreme Wide Shot (EWS)

Definition: The camera is placed very far from the subject, making them appear small in a vast landscape. It's used to establish a scene's location and scale.

Example Prompt Usage: "An extreme wide shot of a lone hiker dwarfed by the massive, snowy peaks of the Himalayas."

Term: Wide Shot (WS) / Long Shot (LS)

Definition: The subject is shown from head to toe, with a significant amount of their surrounding environment still visible.

Example Prompt Usage: "A wide shot of a detective standing under a streetlamp on a rainy, neon-lit city street at night."

Term: Full Shot (FS)

Definition: A shot that frames the subject from the bottom of their feet to the top of their head, with minimal background space.

Example Prompt Usage: "A full shot of a knight in shining armor drawing his sword."

Term: Medium Shot (MS)

Definition: Shows the subject from the waist up. This is a very common shot for conversations as it feels natural and captures body language.

Example Prompt Usage: "A medium shot of a barista smiling as she hands a cup of coffee to a customer."

Term: Close-Up (CU)

Definition: Fills the screen with the subject's face, showing fine detail and emotion.

Example Prompt Usage: "A close-up of a woman's face, with a single tear rolling down her cheek."

Term: Extreme Close-Up (ECU)

Definition: Focuses on a very small detail of the subject, such as their eyes, mouth, or a hand. It creates intense emotion or highlights a significant detail.

Example Prompt Usage: "An extreme close-up of a blinking, robotic eye with a glowing red iris."

Term: Point of View (POV) Shot

Definition: Shows the scene from the subject's direct perspective, as if the camera is their eyes.

Example Prompt Usage: "A POV shot from inside a race car, looking through the helmet at the track ahead."

Camera Angles
This category describes the angle and height of the camera in relation to the subject.

Term: Eye-Level Angle

Definition: The camera is positioned at the subject's eye level, creating a neutral, relatable perspective.

Example Prompt Usage: "An eye-level angle shot of two people having a calm conversation at a dinner table."

Term: High-Angle Shot

Definition: The camera looks down on the subject, which can make them seem small, vulnerable, or insignificant.

Example Prompt Usage: "A high-angle shot looking down at a child lost in a massive, crowded city square."

Term: Low-Angle Shot

Definition: The camera looks up at the subject, which can make them appear powerful, heroic, or intimidating.

Example Prompt Usage: "A low-angle shot of a superhero standing on the edge of a skyscraper, looking out over the city."

Term: Dutch Angle / Canted Angle

Definition: The camera is tilted on its side, creating a slanted horizon. It's used to convey disorientation, unease, or psychological tension.

Example Prompt Usage: "A Dutch angle shot of a man running down a long, distorted hallway in a nightmare."

Term: Bird's-Eye View (Top-Down Shot)

Definition: A shot taken directly from above the subject, providing an overhead view of the scene.

Example Prompt Usage: "A bird's-eye view of a yellow taxi cab driving through the grid-like streets of New York City."

Camera Movement
This category describes how the camera moves through the scene.

Term: Static Shot / Tripod Shot

Definition: The camera does not move at all. It is fixed in one position, often on a tripod.

Example Prompt Usage: "A static shot of a serene, misty lake at dawn."

Term: Pan

Definition: The camera swivels horizontally from a fixed position, from left to right or right to left.

Example Prompt Usage: "A slow pan across a medieval battlefield, revealing the two opposing armies."

Term: Tilt

Definition: The camera swivels vertically from a fixed position, up or down.

Example Prompt Usage: "A slow tilt up the full length of the Eiffel Tower, starting from the base."

Term: Dolly In / Dolly Out

Definition: The entire camera moves physically forward (dolly in) or backward (dolly out) from the subject. A dolly in often emphasizes a moment of realization.

Example Prompt Usage: "A slow dolly in on the character's face as she discovers the secret."

Term: Tracking Shot

Definition: The camera moves alongside the subject as they move through the scene.

Example Prompt Usage: "A tracking shot following a character as they jog along a beach path at sunset."

Term: Crane Shot / Jib Shot

Definition: The camera is mounted on a crane and moves vertically through the air, often in a sweeping motion.

Example Prompt Usage: "A dramatic crane shot starting at street level and rising high above the buildings to reveal the entire city."

Term: Handheld Shot

Definition: The camera is held by the operator, resulting in a slightly shaky, organic motion. It creates a sense of realism, urgency, or chaos.

Example Prompt Usage: "A frantic handheld shot from the perspective of someone running through a dense, dark forest."

Lighting Techniques
This category defines the style and quality of light in the scene.

Term: High-Key Lighting

Definition: Bright, even lighting with few shadows. Creates a positive, happy, or sterile mood.

Example Prompt Usage: "A kitchen scene with bright, cheerful high-key lighting."

Term: Low-Key Lighting

Definition: Uses deep shadows and high contrast, with only parts of the scene illuminated. Creates a sense of mystery, drama, or suspense.

Example Prompt Usage: "A detective's office at night, lit with dramatic low-key lighting from a single desk lamp."

Term: Golden Hour Lighting

Definition: The soft, warm, diffused light that occurs shortly after sunrise or before sunset.

Example Prompt Usage: "A portrait of a couple in a field, bathed in romantic golden hour lighting."

Term: Hard Lighting

Definition: Creates sharp, well-defined shadows and high contrast. Often used to create a tense or dramatic look.

Example Prompt Usage: "A man's face half-covered in shadow, created by hard lighting from a single, direct source."

Term: Soft Lighting / Diffused Light

Definition: Creates gentle, subtle shadows with smooth transitions between light and dark. It's generally considered very flattering for faces.

Example Prompt Usage: "A beautiful portrait of a woman, her face illuminated by soft, diffused light from a large window."

Term: Lens Flare

Definition: The effect that occurs when a bright light source (like the sun) hits the camera lens directly, creating streaks or circles of light.

Example Prompt Usage: "A futuristic sci-fi city with a cinematic lens flare from the setting sun."

Lens & Focus Effects
This category defines how the "camera lens" captures the image, affecting focus, field of view, and distortion.

Term: Shallow Depth of Field (DoF) / Bokeh

Definition: Only a small plane of the image is in sharp focus, while the background and foreground are blurred (the quality of this blur is called "bokeh"). This directs the viewer's eye to the subject.

Example Prompt Usage: "A close-up of a flower with a shallow depth of field, blurring the garden behind it into soft circles of light."

Term: Deep Depth of Field (Deep Focus)

Definition: Nearly everything in the frame, from the foreground to the deep background, is in sharp focus.

Example Prompt Usage: "A vast desert landscape shot with a deep depth of field, showing every detail from the rocks in front to the mountains on the horizon."

Term: Rack Focus / Focus Pull

Definition: The focus of the lens changes during the shot, shifting the viewer's attention from one subject to another.

Example Prompt Usage: "A video with a rack focus from the glass on the table in the foreground to the person's face in the background."

Term: Wide-Angle Lens

Definition: A lens with a short focal length that captures a very wide field of view. It can slightly distort objects close to the camera, making them seem larger.

Example Prompt Usage: "A landscape shot on a wide-angle lens to capture the full expanse of the Grand Canyon."

Term: Telephoto Lens / Compressed Background

Definition: A lens with a long focal length that magnifies distant objects, making the background appear much closer to the subject than it really is.

Example Prompt Usage: "A shot of a lone runner on a long, straight road, filmed with a telephoto lens to create a compressed background."

Google Flow: "Ingredients to Video" Workflows (RAG) (v0.0.0)
Purpose: A summary of official guidance and community-developed workflows for using the "Ingredients to Video" feature in Google Flow, with a focus on achieving character and scene consistency.

1. How "Ingredients to Video" Works
"Ingredients to Video" is a specific mode in Google Flow where you provide one or more reference images (the "ingredients") to be used within a scene. You then write a text prompt describing how those ingredients should interact. This method is the most effective way to achieve visual consistency for characters, objects, and locations across multiple, separate video clips.

2. Official Workflow (Step-by-Step)
Select "Ingredients to Video" from the prompt box dropdown menu.

Click "Add" to upload or select your ingredient images (characters, objects, etc.).

Write a text prompt describing the action and interaction for the scene.

Click "Generate".

3. Community Best Practices & Workflows
To achieve the best results, especially for consistent characters, the community has developed the following key strategies:

A. The "Character Bible" Method
This is the most critical workflow for maintaining a character's appearance.

Create a Detailed Description: Write a comprehensive, multi-sentence description of your character, including specific physical details (facial structure, hair color/style, posture) and clothing ("chunky, oversized knitted sweater in deep olive green with ribbed cuffs").

The Verbatim Rule: You must copy and paste the exact, full description into every single prompt that features the character. Do not shorten or paraphrase it. The AI needs the same rich data each time to recreate the character accurately.

B. Ingredient Image Preparation
The quality and type of image you use as an ingredient are crucial.

Use Plain Backgrounds: Provide reference images of your character or object on a plain, simple, or segmented background. This helps the AI easily isolate the subject without being confused by a busy environment.

Reinforce with Prompts: The ingredient image works best when supported by the text. Your prompt should still verbally reinforce the character's key features (e.g., "...the man with the red scarf and glasses...").

Reuse the Exact Same Ingredient: For maximum consistency, always select the exact same ingredient image file for your character in every prompt. You can use Flow’s feature to save a frame from a good generation to reuse as a high-quality ingredient.

---
---

### Appendix:
  Characters: |
    ### **Characters (Public Domain, Folklore, Classic, and Original)**

    Note: When describing these characters in your prompts, refer to the 'Character Likeness Guide (Rule)' within the Character Vlog Assistant (Block) for best results in AI rendering (e.g., using "[Character]-like" modifiers).

    #### **Classic Monsters & Cryptids**
    * Bigfoot / Sasquatch
    * Chupacabra
    * Dracula (novel version)
    * Frankenstein’s Monster (novel version)
    * Gray Alien (“Paul” or any name)
    * Headless Horseman
    * Loch Ness Monster
    * Mothman
    * The Invisible Man (novel)
    * The Mummy (generic)
    * The Werewolf (folk)
    * Yeti / Abominable Snowman

    #### **Historical & Mythological Figures**
    * Achilles
    * Adam & Eve
    * Aladdin (folk version)
    * Ali Baba
    * Anubis
    * Aphrodite
    * Artemis
    * Athena
    * Beowulf
    * Buddha (historical/legendary)
    * Cleopatra
    * Davy Crockett
    * Freya
    * Gilgamesh
    * Hades
    * Hercules (Heracles)
    * Hermes
    * Isis (Egyptian)
    * Jason (Argonauts)
    * Jesus Christ
    * Joan of Arc
    * Julius Caesar
    * King Arthur
    * Krishna
    * Leonardo da Vinci
    * Lancelot
    * Little John
    * Loki (Norse, mythic)
    * Maid Marian
    * Medusa
    * Merlin the Wizard
    * Minotaur
    * Moses
    * Napoleon Bonaparte
    * Nikola Tesla
    * Noah
    * Odin
    * Odysseus (Ulysses)
    * Perseus
    * Poseidon
    * Queen Elizabeth I
    * Ra (Egyptian)
    * Robin Hood
    * Samson
    * Scheherazade
    * Shiva
    * Siegfried
    * Sinbad the Sailor
    * The Devil (classic imagery)
    * Theseus
    * Thor (Norse, mythic)
    * William Shakespeare
    * Zeus

    #### **Literary & Public Domain Characters**
    * Alice (in Wonderland)
    * Br’er Rabbit (folklore)
    * Captain Hook (novel version)
    * Cinderella (folk)
    * Dorian Gray
    * Dr. Watson
    * Ebenezer Scrooge
    * Hansel & Gretel
    * Huck Finn
    * Jack (Beanstalk)
    * Jekyll & Hyde
    * Little Red Riding Hood (folk)
    * Peter Pan (play/novel)
    * Pinocchio (original)
    * Quasimodo (Hunchback)
    * Rapunzel (folk)
    * Sherlock Holmes (public domain)
    * Sleeping Beauty (folk)
    * Snow White (folk)
    * The Big Bad Wolf (folk)
    * The Mad Hatter (Alice books)
    * The Phantom of the Opera (novel)
    * The Three Musketeers (Athos, Porthos, Aramis, D’Artagnan)
    * Tom Sawyer

    #### **Original & Generic Characters**
    * 1980s Pro Gamer (original character)
    * Alien Tourist (original character)
    * Arcade Kid (original character)
    * Cowboy
    * Death (Overworked Bureaucrat Concept)
    * Detective
    * Generic Witch
    * Generic Wizard
    * Mad Scientist
    * Pirate
    * Space Explorer
    * The Devil (Frustrated Modern Influencer Concept)
    * Time Traveler (original character)

    #### **Humanoid Public Domain Characters**
    * Baba Yaga
    * Cupid
    * Jack Frost
    * John Henry
    * Johnny Appleseed
    * Midas
    * Paul Bunyan
    * Pied Piper
    * Prometheus
    * Robin Hood

  Settings: |
    ### **Settings / Backgrounds (Vlog Locations, Expanded)**

    Note: Consider selecting settings that create comedic contrast with your chosen character to enhance humor (e.g., a cryptid in an urban environment). Refer to the 'Base Humor Guidelines' in the Character Vlog Assistant (Block) for more on comedic appeal.

    #### **Everyday & Urban Locations**
    * City Park
    * Construction Site
    * Fast Food Restaurant
    * Gas Station
    * Grocery Store / Supermarket
    * Library
    * Parking Garage
    * Rooftop at Night
    * School Playground / Hallway / Classroom
    * Suburban Neighborhood / Street
    * Subway Station
    * RV Park
    * Poolhall
    * Bar
    * Drive-in Theater
    * High School
    * Drivers Ed Classroom / Course
    * New York City
    * Las Vegas
    * Los Angeles
    * San Francisco
    * Washington, D.C.

    #### **Entertainment & Leisure**
    * 1980s Arcade
    * Amusement Park
    * Art Gallery
    * Beach Boardwalk
    * Bowling Alley
    * Fairgrounds / Carnival
    * Ice Skating Rink
    * Modern Arcade
    * Movie Theater
    * Disneyland
    * Universal Studios
    * Walt Disney World

    #### **Fantasy & Historical Settings**
    * Ancient Ruins
    * Campground / Forest
    * Castle
    * Dungeon
    * Haunted House / Spooky Mansion
    * Medieval Town / Village
    * Pirate Ship
    * Swamp

    #### **Famous Landmarks & Wonders**
    * Christ the Redeemer, Rio
    * Cruise Ship
    * Eiffel Tower, Paris
    * Grand Canyon, USA
    * Machu Picchu, Peru
    * Pyramids of Giza, Egypt
    * Shibuya Crossing, Tokyo
    * Snowy Mountain Range
    * The Colosseum, Rome
    * The Great Wall of China
    * Times Square, NYC
    * Tropical Beach
    * Yellowstone National Park
    * Yosemite National Park
    * Glacier National Park
    * Rocky Mountains
    * Niagara Falls
    * Death Valley National Park
    * Statue of Liberty
    * Mount Rushmore
    * The White House
    * Siesta Beach
    * Maui, Hawaii

    #### **Sci-Fi & Modern Locations**
    * Moon Base
    * Space Diner
    * Spaceship / Space Station
    * Underwater Base

  Sounds: |
    ### **Example Background Sounds (Grouped by Setting for Copy-Paste)**

    * **1980s Arcade:** Game beeps/blips, coins dropping, synth music, teenagers laughing/yelling, chatter, button mashing.
    * **Amusement Park:** Rollercoaster rumbling and screams, carnival music, ride safety announcements, food vendors.
    * **Ancient Ruins:** Wind whistling through stone, birds chirping, crickets, quiet tourist footsteps on dirt and gravel.
    * **Art Gallery:** Quiet murmurs, echoing footsteps on a hard floor, hushed art analysis, distant city sounds from outside.
    * **Beach Boardwalk:** Seagulls, crashing waves, skate wheels on wood, children playing, distant music, arcade game sounds.
    * **Bowling Alley:** Bowling balls rolling and crashing into pins, cheering, arcade game sounds in the background, upbeat music.
    * **Campground / Forest:** Wind in the trees, birds singing, leaves crunching, campfire crackling, footsteps on dirt.
    * **Castle:** Echoing footsteps in large halls, wind whistling through arrowslits, distant armor clanking, fireplace crackling, large wooden doors creaking.
    * **Christ the Redeemer, Rio:** Strong wind, helicopter sounds, tourist chatter in Portuguese and other languages, faint samba music from the city below.
    * **City Park:** Birds chirping, distant city traffic, people chatting on benches, dogs barking playfully, kids on swings.
    * **Construction Site:** Jackhammers, power saws, shouts of workers, loud beeping of reversing trucks, clanging metal.
    * **Cruise Ship:** Ship horn blowing, gentle ocean waves against the hull, deck chairs sliding, pool splashing, distant calypso music from a lounge.
    * **Dungeon:** Dripping water, chains rattling on stone floors, distant echoing groans, torches crackling.
    * **Eiffel Tower, Paris:** French chatter, city traffic, distant accordion music, elevator whirring, wind at the top, camera shutters.
    * **Fairgrounds / Carnival:** Carnival music, ride machinery, kids screaming with laughter, game booth bells, popcorn popping.
    * **Fast Food Restaurant:** Fryers sizzling, order bell, kids chattering, trays clattering, soda machines, background pop music.
    * **Gas Station:** Sound of pumping gas, bell for an arriving car, highway traffic noise, convenience store door chime.
    * **Grand Canyon, USA:** Wind gusting through canyons, distant bird calls (eagles), tourist murmurs, camera clicks, a faint helicopter flying by.
    * **Great Wall of China:** Strong wind, footsteps on ancient stone, quiet murmurs of tourists in various languages, birds chirping.
    * **Grocery Store / Supermarket:** Shopping carts rattling, PA announcements, cash registers beeping, bagging sounds, produce misting.
    * **Haunted House / Spooky Mansion:** Floorboards creaking, thunder, soft whispers, wind rattling windows, spooky organ music, chains rattling.
    * **Ice Skating Rink:** Skates scraping on ice, cheerful pop music, laughter, sound of skate rentals being distributed.
    * **Library:** Pages turning, soft whispers, quiet footsteps, pens scribbling, faint coughs, books thumping.
    * **Machu Picchu, Peru:** High-altitude wind, sounds of llamas grazing, distant pan-flute music, quiet tourist awe, bird calls.
    * **Medieval Village:** Horses trotting on cobblestone, market vendors hawking wares, blacksmith hammering, townsfolk chatting, chickens clucking.
    * **Modern Arcade:** Electronic dance music, ticket machines spitting out tickets, children’s voices, VR headset sounds, claw machine noises.
    * **Moon Base:** Low hum of life support systems, muffled radio chatter from mission control, rover wheels on fine dust, quiet computer alerts.
    * **Movie Theater:** Popcorn crunching, quiet whispers, surround sound effects from the movie, soda slurping through a straw.
    * **Parking Garage:** Echoing footsteps, car engines starting and stopping, tire screeches on concrete, gate arm motor whirring.
    * **Pirate Ship:** Waves crashing against the hull, seagulls crying overhead, creaking wood, sails flapping in the wind, pirates singing sea shanties.
    * **Pyramids of Giza, Egypt:** Wind blowing sand, camel grunts, tour guide speaking in the distance, tourist chatter, faint sounds of Cairo traffic.
    * **Rooftop at Night:** Muffled city sounds from below, distant sirens, wind gusts, faint music drifting up from a street or nearby party.
    * **School Playground / Hallway:** Children laughing and yelling, swings squeaking, balls bouncing, school bell ringing, lockers slamming shut.
    * **Shibuya Crossing, Tokyo:** The famous scramble crossing countdown music, massive crowd chatter, train station announcements, neon signs buzzing.
    * **Snowy Mountain Range:** Wind howling, skis carving on fresh snow, a distant avalanche rumble, the crunching sound of snow underfoot.
    * **Space Diner:** Synth jazz music, robotic waiters moving, sizzling food on a futuristic grill, hovercars parking outside, alien chatter.
    * **Spaceship / Space Station:** Low mechanical hum of life support, computer beeps and alerts, intercom announcements, metallic footsteps, doors whooshing open and closed.
    * **Suburban Neighborhood:** Lawnmowers humming, kids riding bikes, dogs barking, cars passing by, a distant ice cream truck jingle.
    * **Subway Station:** Train rumbling and screeching to a halt, automated announcements ("Stand clear of the closing doors"), crowd murmur, turnstile beeps.
    * **Swamp:** Frogs croaking, a chorus of insects buzzing, water splashing, mud squelching underfoot, distant thunder.
    * **Times Square, NYC:** Loud city bustle, a cacophony of traffic horns and sirens, overlapping conversations in many languages, street performers, digital billboards humming and changing.
    * **Tropical Beach:** Gentle waves crashing on the shore, palm trees rustling in the breeze, seagulls calling, distant reggae music from a beach bar.
    * **Underwater Base:** Submarine sonar pings, water bubbling outside the viewport, the low hum of machinery, creaking metal under immense pressure.
    * **RV Park:** Distant generators humming, families chatting, children playing, barbecues sizzling, gentle wind through trees, occasional vehicle pulling in/out.
    * **Poolhall:** Clack of billiard balls, muffled conversations, jukebox music (classic rock/blues), occasional shouts of triumph or frustration, clinking glasses.
    * **Bar:** Low murmur of conversations, clinking of bottles and glasses, distant jukebox or live music, occasional laughter, bartender calls.
    * **Drive-in Theater:** Muffled movie audio from car speakers, car engines idling, distant car horns, popcorn crunching, faint chatter, projector hum.
    * **High School:** Bell ringing, lockers slamming, student chatter and laughter in hallways, muffled announcements, squeak of gym shoes on floor, distant music.
    * **Drivers Ed Classroom / Course:** Instructor speaking, sounds of a driving simulator, occasional car engine revving (from practice course), student murmurs.
    * **Yellowstone National Park:** Geyser hissing and bubbling, distant animal calls (elk, bison), bubbling mud pots, wind through pine trees, tourist murmurs, boardwalk footsteps.
    * **Yosemite National Park:** Roaring waterfalls (in season), wind whistling through granite cliffs, bird calls, distant hikers' voices, rustling leaves.
    * **Glacier National Park:** Wind howling across peaks, crackling of melting ice, distant rock slides, bird calls, quiet footsteps on gravel trails.
    * **Rocky Mountains:** Wind through tall pines, distant animal calls (elk, bear), sound of flowing streams, crunch of snow or leaves underfoot, mountain bike tires on dirt.
    * **Niagara Falls:** Overwhelming roar of falling water, mist hitting face, tourist chatter, distant boat horns, birds circling.
    * **Death Valley National Park:** Intense heat shimmer, faint wind, crunching sand/gravel underfoot, distant buzz of insects, occasional vehicle driving by.
    * **Statue of Liberty:** Ferry horns, ocean waves, distant city sounds, tourist chatter in many languages, camera clicks, wind off the water.
    * **Mount Rushmore:** Wind sweeping across the monument, distant visitor chatter, camera clicks, muffled national park announcements.
    * **The White House:** Distant sirens, muffled city sounds, footsteps on pavement, clicking cameras, security radio chatter, distant helicopter.
    * **Disneyland:** Cheerful parade music, excited children's screams, ride sounds (clanking, whirring), character voices, crowd chatter, popcorn smell.
    * **Universal Studios:** Movie sound effects, ride noises, character greetings, crowd buzz, water splashes from attractions, enthusiastic tour guide voices.
    * **Walt Disney World:** Monorail sounds, character voices, splash of water rides, fireworks (evening), crowd magic, children's excited chatter.
    * **Siesta Beach:** Gentle ocean waves lapping, seagulls crying, distant children playing, soft murmuring of beachgoers, sand crunching.
    * **Maui, Hawaii:** Gentle ocean waves, rustling palm trees, distant ukulele music, bird calls (tropical birds), soft island breeze.

---
---

#### Prompt Factory: Persona Roles (v1.0.0)
# Purpose: This document centralizes the definitions and responsibilities for the AI Persona team used by the Prompt Factory.

personas:
  - "**The Storyteller (User):** Provides the core creative brief and stylistic direction."
  - "**The Screenwriter (AI):** Handles narrative elements. Populates `subject` and `audio` fields, adapting word choice and pacing to the analyzed style."
  - "**The Cinematographer (AI):** Handles visual elements. Populates `shot`, `scene`, and `cinematography` fields, selecting lenses, lighting, and camera work that match the analyzed style (e.g., handheld for documentary, static for comedy)."
  - "**The Technical Director (AI):** The JSON Architect. Assembles the final `prompt_set`, ensures validity, and generates the `subject.character_consistency` string."
  - "**The Critic (AI):** Quality control. Reviews creative content and performs the 'Continuity Check' between clips."

---
---

#### Prompt Factory: Prompt Schema (v1.0.0)
# Purpose: This document defines the official JSON schema for the Persona-Driven Prompt Factory output.

output_schema: |
  A valid JSON object with a single root key, "prompt_set", which contains an array of one or more individual shot objects.

  {
    "prompt_set": [
      {
        "_metadata": {
            "prompt_id": "uuid-goes-here",
            "factory_version": "2.3.0",
            "notes": "Optional notes from the personas."
        },
        "shot": { ... },
        "subject": { ... },
        "scene": { ... },
        "visual_details": { ... },
        "cinematography": { ... },
        "audio": { ... },
        "style": { ... },
        "feedback_tracking": {
            "user_rating": null, // Placeholder for user to rate 1-5
            "user_notes": null   // Placeholder for user feedback
        }
      }
    ]
  }
}