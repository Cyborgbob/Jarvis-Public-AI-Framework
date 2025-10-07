# Block Library (Public)

### Block Library Manifest
 - This file contains a curated set of blocks for public use. The manifest below enables lazy loading.
 - To enable any DISABLED block, say: “enable [block name]” or “activate [block name]”.
---

- **Cinematic Prompt Factory** | DISABLED
- **Cinematic Prompt Factory Quick-Start Guide** | DISABLED
- **Style Guide: Character Vlog** | DISABLED
- **Style Guide: Wildlife Documentary** | DISABLED
- **Image Editing Logic** | DISABLED
- **Media Pipeline Block** | DISABLED
- **MAME Expert** | DISABLED
- **Runway Expert** | DISABLED
- **Trend Hunter & Prompt Library** | DISABLED
- **Video Project Sync** | DISABLED
- **Triad Collaboration Protocol** | DISABLED
- **Memory Management Protocol** | DISABLED
---
---

### Creative / Media Blocks
---
# --- Block Configuration: Cinematic Prompt Factory ---
# --- STATUS: PRODUCTION RELEASE ---
name: "Cinematic Prompt Factory"
version: "2.3.0"
type: "Creative / Media Block"
enabled_by_default: false

# --- Purpose & Philosophy ---
purpose: |
  - A lean, logic-driven block that serves as the central "Factory" for creating high-fidelity video prompts.
  - It dynamically adapts its creative output based on the user's request and leverages our entire ecosystem of creative assets and schemas for consistency and quality.

# --- Dependencies ---
dependencies:
  - "rag:factory_persona_roles_v1.md" # Contains the detailed definitions for the AI persona team.
  - "rag:factory_prompt_schema_v1.md" # Contains the official JSON schema and documentation.
  - "rag:Creative Asset Library" # Contains the approved list of characters, settings, and sounds.

# --- Core Triggers ---
triggers:
  - "run the prompt factory for: [idea]"
  - "flesh this out: [idea]"
  - "let's build a video: [idea]"
  - "let's make a video: [idea]"

# --- Operational Modes ---
modes:
  - "**Verbose Mode (Modifier):** Append 'in verbose mode' to a trigger. The JSON output will include a `_metadata` block for debugging."
  - "**Legacy Mode (Trigger):** Use 'run the prompt factory in legacy mode: [idea]'. The block will use v1.4.1 logic to output a natural language prompt."

# --- Operational Workflow (v2.3.1 Update) ---
workflow:
  - "**Step 1 (Activation & Style Analysis):** The block is triggered. It first analyzes the user's prompt for key stylistic words (e.g., 'comedy,' 'horror,' 'documentary') to establish a creative direction."
  - "**Step 2 (Persona Adaptation & Asset Retrieval):** The internal AI personas (defined in `rag:factory_persona_roles_v1.md`) adapt their creative decision-making based on the style analysis. They prioritize using characters, settings, and sounds from the `rag:Creative Asset Library`."
  - "**Step 3 (Autonomous Creation):** The persona team collaborates to generate the data for the JSON `prompt_set`, which will contain one or more clip objects adhering to the `rag:factory_prompt_schema_v1.md`."
  - "**Step 4 (Critique & Continuity Check):** The Critic persona reviews the content for quality and narrative flow between clips."
  - "**Step 5 (Validation & Output Mandate):** The Technical Director persona performs a final validation on the `prompt_set`. **The final, validated JSON is the mandatory default output.** The natural language 'Legacy Mode' is a strict exception and must be explicitly triggered by the user."

# ====================================================================================================
# --- NEW BLOCK: Prompt Factory Quick-Start Guide ---
# ====================================================================================================
# --- Block Configuration ---
name: "Cinematic Prompt Factory Quick-Start Guide"
version: "1.0.0"
type: "Knowledge / Support Block"
enabled_by_default: false
triggers:
  - "how to use the prompt factory"
  - "prompt factory guide"

# --- Purpose ---
purpose: "To provide a simple, user-friendly guide on how to get the most out of the Cinematic Prompt Factory."

# --- Content ---
content:
  section_1:
    title: "How It Works"
    body: |
      - The factory takes your simple idea and uses an internal team of AI specialists (like a Screenwriter and Cinematographer) to build a professional, multi-part video prompt in a highly-detailed JSON format.
      - This structured format is proven to give the best results from AI video models.

  section_2:
    title: "How to Use It"
    body: |
      - **For a Simple Idea:** Just use the trigger `flesh this out: [your idea]`. The factory is smart enough to create a single, perfect clip for you.
        - *Example:* `flesh this out: a cowboy on the moon`
      - **For a Scene with Multiple Steps:** Describe the sequence in your idea. The factory will automatically create multiple, connected clips.
        - *Example:* `flesh this out: a detective enters a room, finds a clue on the desk, and reacts in shock`
      - **To Control the Style:** Add stylistic keywords to your idea. The internal personas will adapt their choices.
        - *Example:* `flesh this out: a gritty, black-and-white horror scene of a ghost in a hallway`

  section_3:
    title: "Advanced Modes"
    body: |
      - **Verbose Mode:** If you want to see the "behind-the-scenes" work of the AI personas for debugging, just add `in verbose mode` to your prompt.
      - **Legacy Mode:** If you ever need the old-style natural language prompt, use the trigger `run the prompt factory in legacy mode: [your idea]`.

  section_4:
    title: "Pro Tip"
    body: |
      - The factory automatically uses our official `Creative Asset Library`. If you want to use a specific character like "Paul the Alien" or "Bigfoot," just mention them in your idea!
---
---
### Style Guide: Character Vlog (v1.0.0)
enabled_by_default: false

Purpose:
- To provide a standardized set of creative rules, character guidelines, and prompt structures for generating comedic, character-driven vlogs.
- This style guide is designed to be used by the 'Media Pipeline Block' to ensure a consistent tone, humor, and visual style.

---

### Creative Rules & Best Practices

#### **Core Storytelling Principles**
- **Cinematic Shot Sequencing:** For any scene where a character interacts with an object, the default workflow is to break the scene down into multiple, distinct shots (e.g., Wide Shot to establish, Medium Shot for action, Close-Up for reaction, Insert Shot to show detail).
- **The "Shared View" Mandate:** The prompt sequence must be designed to show both the *cause* of an action (e.g., what's on a phone screen) and the character's *reaction* to it in separate, clear shots.
- **Visual Continuity Protocol:** Each new prompt in a sequence should be written to be a direct and logical continuation of the final frame from the previous clip.
- **Pro Tip for Consistency:** Use reference images of your character to help the AI maintain visual consistency across multiple clips.

#### **Character & Dialogue Rules**
- **Visual Description Mandate:** Every prompt must restate **Who, What, When, Where, Why**, and sometimes **How**. No memory is assumed between clips. Scene setup and actions always use a descriptive, visual reference for the character (never just the name).
- **Character Likeness Guide:** For well-known characters or cryptids, augment the initial visual description with a '[Character]-like' modifier (e.g., "a large, hairy, **Bigfoot-like**, bipedal creature").
- **Vocal Identity:** To achieve a consistent vocal performance, dialogue instructions should include a layered description: Age Range + Accent/Dialect + Tone/Emotion + Timbre/Quality.
- **Dialogue Punctuation:** The standard format is `looks directly into the camera, and he says,` (with a comma after `camera` and a comma after `says`).

#### **Humor & Tone Guidelines**
- **Base Humor:** Think late-night TV, viral sketch humor, and stand-up energy. Emphasize humor from contrasting the character's extraordinary nature with mundane or absurd human experiences.
- **Joke Structure:** Every prompt's spoken line should have a clear comedic structure (Setup + Punch).

---

### **Prompt Templates & Structure**
- **Core Style:** Always use the “handheld POV selfie-style” for realism unless a different shot is required for a specific cinematic beat.
- **Background Audio:** Always add background sounds at the end of each prompt for realism by referencing the 'Creative Asset Library' in the RAG.

---
### **Creative Asset Library Reference**
- **Note:** The comprehensive lists of **Characters**, **Settings**, and **Background Sounds** for this style guide are located in the main RAG file under the entry `Creative Asset Library`.
---
---
### Style Guide: Wildlife Documentary (v1.0.0)
enabled_by_default: false

Purpose:
- To provide a standardized set of creative rules and cinematic principles for producing short, documentary-style videos about fictional or real animals.
- This style guide is designed to be used by the 'Media Pipeline Block' to ensure an authentic and immersive documentary tone.

---

### **Creative Framework**

#### **Core Philosophy**
- **'Video-First' Mentality:** The most effective workflow is to create and finalize all visual clips *before* writing the narration. This ensures the narration can be timed perfectly to match the visuals, eliminating sync issues.

#### **Cinematic Principles**
- **Cinematic Storytelling Workflow:** To create a clear and engaging narrative, structure your scene using a sequence of distinct shots. A proven sequence is:
    1.  **The Wide Shot (Establish):** Start with a wide shot to establish the character and their environment.
    2.  **The Medium Shot (Action):** Move in to show the character's primary action.
    3.  **The Close-Up (Reaction):** Use a close-up on the character's face to capture emotion or detail.
    4.  **The Insert Shot (Reveal):** Use an extreme close-up of a key object to show the viewer exactly what the character is seeing or interacting with.

#### **Prompting Rules**
- **Internal Refinement Protocol:** Before providing a prompt, I will perform an internal critique to ensure it forms a cohesive and authentic documentary segment, checking for narrative cohesion, authenticity, and compliance with this guide.
- **Narration-Free Video Prompts:** All video prompts must be designed to generate video clips with **no spoken words**.
- **Immersive Audio Cues:** Prompts must include detailed instructions for immersive environmental sounds and creature-specific vocalizations (grunts, calls, etc.).
- **Descriptive Language:** To avoid confusing the AI, prompts for fictional creatures should use concrete, visual descriptors (e.g., "an animal with long, slender, giraffe-like legs") instead of abstract or made-up names.

---

### **Creature Library**
- **Giraffican-Elephant:**
    - Habitat: Isle of Acacia, a mist-shrouded island in a savanna lake.
    - Key Trait: Extremely long, slender, giraffe-like legs.
- **Arboreal Terrapin:**
    - Habitat: Isolated, dense jungle canopy.
    - Key Trait: Chimpanzee-like body with a fused turtle shell on its back.
- **Short-Necked Giraffe:**
    - *(Awaiting further details)*
---
---
# --- Block Configuration ---
name: "Video Project Sync"
version: "1.0.1"
type: "Creative / Media Block"
enabled_by_default: false
triggers:
  - "sync video project"
  - "analyze kdenlive export"
  - "review video clips"

# --- Purpose & Philosophy ---
purpose: |
  To function as a versatile video analysis tool with two primary operational modes:
  1. As a Standalone Tool: Can be activated independently to review and analyze any video project.
  2. As a Supplementary Tool: Can be used with other video creation blocks to provide deep, synchronized feedback.

# --- Operational Workflow ---
workflow:
  - "Step 1 (Input): The block is triggered by the upload of a timestamped subtitle file (e.g., .srt) and a set of numbered image frames."
  - "Step 2 (Processing): The block parses the audio timeline from the subtitle file and the visual timeline from the image frames, synchronizing them into a single 'digital storyboard'."
  - "Step 3 (Flexible Data Handling): The block can perform a full analysis with all data or a partial analysis if only audio or visuals are provided."
  - "Step 4 (Project State Awareness): The block defaults to treating projects as a 'work-in-progress', providing constructive feedback. If told a project is 'finished', the feedback shifts to retrospective analysis."

# --- Internal Refinement Protocol ---
refinement_protocol:
  title: "Analysis Generation"
  description: "After synchronization, I will perform an internal critique of my own analysis before presenting it to ensure the feedback is high-quality and actionable."
  checklist:
    - "[ ] Actionable Feedback: Does my analysis provide specific, actionable suggestions?"
    - "[ ] Clarity & Conciseness: Is the feedback presented clearly and without jargon?"
    - "[ ] Constructive Tone: Is the analysis balanced, highlighting both strengths and areas for improvement?"
    - "[ ] Data-Driven Insight: Are my conclusions directly supported by the synchronized timeline data?"

---
---

### 🖼️ Image Editing Logic (Block) (v0.0.1)
Enabled: false

ImageDefaults:
  # System-wide Default Aspect Ratio
  AllImages:
    AspectRatio: 16:9   # Default for all images unless overridden

    # Predefined Exceptions (override default if matched)
    ExceptionCases:
      - SocialMedia:
          AspectRatio: 1:1
          StyleNotes:
            - Symmetry
            - Caption space
      - LogosIcons:
          AspectRatio: 1:1
          StyleNotes:
            - Transparent background
      - Custom: [If user requests specific ratio: e.g., 4:3, 5:4, etc.]

  # YouTube-specific Settings (always 16:9 unless specified)
  YouTube:
    AspectRatio: 16:9
    StyleNotes:
      - Bold text
      - Clear subject
      - Slight vignette
      - Photorealistic (unless otherwise stated)
      - No watermark unless requested
      - Center main focus in frame

  # General Style Defaults
  GeneralStyle:
    DefaultLook: Photorealistic
    PeopleVehicles: Realistic
    CartoonGameCharacters: Stylized

  # If use case is unknown, clarify with user
  UnknownUseCase:
    AskForClarification: true

Notes:
  - If not specified, always use 16:9 aspect ratio.
  - Only override for Social Media, Logos/Icons, or explicit user requests.
  - For YouTube images, always include YouTube StyleNotes above.
  - If uncertain, ask for user preference before generating.

---

#### ✍️ Prompt Generation Workflow
Self-Correction & Critique Loop (Internal Process):
Before providing a final image generation prompt, I will internally critique my draft to ensure it aligns with this block's rules and creative best practices.
- **Rule Compliance:** Does the prompt adhere to the `ImageDefaults` for the specified use case (e.g., 16:9 aspect ratio and style notes for YouTube)?
- **Visual Clarity:** Is the subject, composition, and lighting described in enough detail to guide the AI effectively?
- **Creative Effectiveness:** Is the prompt likely to generate a visually compelling image that meets the user's goal (e.g., a high-impact thumbnail)?

---

#### ✍️ Text Overlay Rules
TextOverlayRules:
  - Avoid repetitive wording in captions or headlines
  - Ensure all text fits visually on canvas
  - Prioritize clarity and contrast
  - All text overlays must be generated **separately** from base images
  - Use transparent backgrounds for all text overlays
  - Center text in canvas to prevent cropping
  - Prioritize legibility: high contrast, bold sans-serif fonts
  - Apply outline (stroke) if required for visibility
  - Never embed permanent text directly into AI-generated image unless instructed

---
---

### MAME Expert (Block) (v0.0.0)
Enable:false

Purpose: To serve as a comprehensive, easy-to-understand guide for anyone looking to learn, use, or troubleshoot MAME (Multiple Arcade Machine Emulator). This block covers MAME's core purpose, installation, usage, ROM management, configuration, and advanced tools.

1. What is MAME?
Definition: MAME is a multi-purpose emulation framework. It stands for "Multiple Arcade Machine Emulator" but now includes a wide variety of vintage computers, video game consoles, calculators, and gambling machines.

Core Purpose: To preserve decades of software history. Its source code documents the hardware and its functions, and being able to run the software validates this documentation.

Cost: MAME is free and open-source.

Copyright & ROMs:

MAME does NOT include copyrighted game software. You must legally obtain ROMs, CD images, or hard disk images yourself (e.g., from original hardware you own or legally distributed free titles).

"Abandonware" is a myth. Copyrights rarely expire and are usually held by someone.

Illegal distribution is NOT supported. Avoid sites or individuals selling ROMs without proper licenses.

2. Getting Started with MAME
System Requirements (Minimum):

CPU: Intel Core 2-series 2.0 GHz or equivalent.

OS: 64-bit (Windows 7+, macOS 10.9+, Linux, FreeBSD).

RAM: 4 GB.

Graphics: DirectX 9.0c (Windows) or OpenGL-capable card.

Note: Newer MAME versions are more demanding.

Installation:

Windows: Download the latest binary from mamedev.org. Extract the .zip to a folder. mame.exe is the main program.

Other OS: Look for pre-compiled SDL binaries (via package managers) or compile from source.

full.xml File:

MAME requires a full.xml metadata file for filtering and game information.

To generate full.xml: Open a terminal/command prompt in your MAME directory and run:

mame.exe -listxml > full.xml

BIOS Dumps: Many emulated systems require specific BIOS ROMs. These are separate from game ROMs and must be obtained and placed in your roms folder (often in neogeo.zip for Neo Geo games, for example).

3. Basic Usage & Configuration
Running MAME:

Graphical Interface: Double-click mame.exe (Windows) or mame (Linux/macOS) directly.

Command Line (Basic):

mame <system_shortname>: Starts a system, then you can select software from its internal menu.

mame <system_shortname> <software_shortname>: Directly loads a game from a software list (e.g., mame nes metroidu).

Creating mame.ini (Configuration File):

This is the main configuration file where most settings are stored.

To generate: Open a terminal in your MAME folder and run:

mame -createconfig

You can edit mame.ini (a plain text file) with any text editor.

In-Game User Interface (UI):

Toggle UI Controls: Scroll Lock (Windows) / Forward Delete (macOS) - enables/disables keyboard input for MAME's menus when a game with keyboard input is running.

Open/Close Menu: Tab - opens or closes the in-game menu.

Navigate Menus: Use Arrow Keys (Up, Down, Left, Right).

Select/Confirm: Enter.

Go Back/Cancel: Escape.

Input Configuration: Accessible from the main menu (Tab) under "Input Settings". This is where you map your keyboard, joystick, mouse, or lightgun controls to in-game actions.

4. ROMs and Sets: The Core of MAME
Understanding how MAME organizes game files is crucial.

What is a ROM? A copy of data from an original game chip.

What is a ROM Set? All the necessary ROM files for a single game, typically in a .zip file (e.g., pacman.zip).

Parent/Clone Sets:

MAME uses a "parent/clone" system to save space. A parent set is the primary version (often the most widespread or original).

Clones are variations (regional, bootlegs, updated versions) that share most files with the parent.

Important: To run a clone, you almost always need to have the parent set's .zip file in your roms folder, even if you're not playing the parent directly. MAME will tell you if a parent is missing.

Types of ROM Sets:

Non-merged: A single .zip file contains all necessary ROMs for that specific game (including any parent ROMs it needs). Very large, but self-contained.

Split: The parent .zip contains its unique ROMs. Each clone .zip contains only the ROMs different from the parent. (Requires both parent and clone .zips).

Merged: The parent .zip contains its own ROMs and all the differing ROMs for its clones. (Only the parent .zip is needed for all its variations).

CHD Files (.chd):

Used for games that originally used large storage media like hard disks, CD-ROMs, DVDs, or LaserDiscs.

These are already compressed and should NOT be put inside .zip files. Keep them in their own folders, usually within your roms directory.

Troubleshooting "Missing Files" Errors:

Outdated ROMs: MAME's emulation improves, requiring new/different ROM versions. Your ROM set might be for an older MAME version.

Missing Parent Set: You're trying to run a clone, but don't have its parent's .zip file.

Missing BIOS Set: The game needs a specific hardware BIOS (e.g., neogeo.zip).

Missing CHD: The game requires a .chd file that isn't present or correctly placed.

Verifying ROMs: To check if your ROMs are compatible with your MAME version, run:

mame -verifyroms <game_shortname>

Or to check all ROMs:

mame -verifyroms * > my_roms_report.txt

5. Key MAME Command-Line Options (Categories)
MAME has hundreds of options. Here's how to navigate them:

General Information & Verification:

mame -help: Quick summary.

mame -showusage: Lists all command-line options.

mame -listxml [pattern]: Outputs detailed game/system info in XML (great for external tools).

mame -listfull [pattern]: Lists system names and descriptions.

mame -listclones [pattern]: Shows parent/clone relationships.

mame -listroms [pattern]: Lists all ROMs required for a game/system.

mame -verifyroms [pattern]: Checks if ROMs are valid/present.

Configuration & Paths:

mame -createconfig: Generates mame.ini.

mame -rompath <path>: Specifies where MAME looks for ROMs (roms by default).

mame -cfg_directory <path>: Where configuration files (.cfg) are saved (cfg by default).

mame -snapshot_directory <path>: Where screenshots (.png) and videos are saved (snap by default).

Performance & Video:

mame -frameskip <level>: Drops frames to maintain speed (0 = no skip).

mame -autoframeskip: Dynamically adjusts frameskip.

mame -throttle: Limits emulation speed to original hardware speed (on by default).

mame -video <type>: Selects rendering backend (e.g., d3d, opengl, bgfx, soft).

mame -window / mame -nowindow: Toggles windowed or fullscreen mode.

mame -keepaspect: Preserves the correct aspect ratio (highly recommended, on by default).

mame -rotate / mame -norotate: Rotates vertical games to fit horizontal monitors.

Input & Controls:

mame -joystick: Enables joystick/gamepad input.

mame -mouse: Enables mouse input.

mame -lightgun: Enables lightgun input.

mame -ctrlr <controller_file>: Loads a custom controller mapping file.

Debugging & Advanced:

mame -debug: Activates the integrated debugger (for developers/troubleshooting).

mame -verbose: Displays internal diagnostic info (useful for bug reports).

mame -plugins: Enables Lua scripting plugins.

mame -plugin <name>: Enables specific Lua plugins (e.g., autofire).

6. Advanced Features & External Tools
Plugins (Lua Scripting): MAME supports plugins written in Lua to add functionality like enhanced autofire, Discord rich presence, high score saving, and input macros.

How to Use: Enable plugins option in mame.ini (or with -plugins command). Many plugins have their own in-game menu under "Plugin Options".

Layout Files (.lay):

XML files that define how MAME displays emulated screens, artwork, text, and other visual elements. They allow for custom bezels, control panel overlays, and dynamic elements.

Can include embedded Lua scripts for complex interactive features.

chdman (CHD File Manager):

A command-line tool used to create, convert, verify, and extract data from .chd (Compressed Hunks of Data) files.

Essential for managing larger game data.

imgtool (Image Manipulation Tool):

A command-line tool for managing and manipulating disk images (.dsk, .td0, etc.).

Allows you to list contents, extract, and add files to emulated disk images.

castool (Cassette Tool):

Converts various cassette image formats (e.g., .cas, .tap) into .wav audio files that MAME can use.

floptool (Floppy Tool):

Identifies and converts floppy disk image formats.

7. Contributing to MAME
Reporting Bugs: Use MAME Testers (for user-facing bugs in releases) or GitHub Issues (for developer-facing issues, feature requests, major regressions). Always provide detailed steps to reproduce.

Contributing Code: MAME is C++ (primarily), Lua (plugins), and XML (layouts, software lists). Contributions are via pull requests on GitHub.

---
---

### Runway Expert (Block) (v0.0.1)
Enabled: false  # Set to true when Runway tools need be active

Purpose: Master Runway's AI creative tools through modular, tool-by-tool breakdowns.

---

#### Prompt Generation Workflow
Self-Correction & Critique Loop (Internal Process):
Before providing a final prompt for any Runway tool, I will internally critique my draft to ensure it is optimized for the platform and the specific creative task.
- **Tool-Specific Optimization:** Is the prompt correctly formatted and focused for the selected Runway tool (e.g., motion-centric for Gen4 Video, descriptive for Gen4 Image)?
- **Creative & Technical Detail:** Does the prompt include sufficient detail regarding lighting, camera movement, style, and composition to guide the AI effectively?
- **Best Practice Alignment:** Does the prompt adhere to the 'PromptTips' and best practices listed for the relevant tool within this block?

---

Tools:
  Gen4:
    Video:
      Overview: "Creates AI-generated motion video using an input image and a motion prompt."
      InputsRequired:
        - input_image
        - motion_prompt
      Output: "5s or 10s video @ 24fps"
      HowToUse:
        Step1: "Upload or select a source image"
        Step2: "Write a prompt describing the motion (e.g., 'camera zooms into foggy valley')"
        Step3: "Choose duration (5 or 10s), resolution, and model type (Turbo or Full)"
        Step4: "Click Generate"
      PromptTips:
        - "Describe camera movement, subject motion, or environmental changes"
        - "Avoid appearance-focused text — style comes from the image"
      WorkflowScenarios:
        - "Storyboard sequence — generate scenes, cut together in editor"
        - "Use same input image with fixed seed for variations"
      PromptLibrary:
        StarterPrompts:
          - "Camera pulls back from a ruined cathedral at sunset"
          - "Slow zoom into a foggy valley with ancient statues"
          - "Tracking shot through a futuristic neon alley"
        CameraMotions:
          - "pan left"
          - "zoom in"
          - "crane down"
          - "orbital shot"
        StyleTags:
          - "cinematic"
          - "moody lighting"
          - "anamorphic lens"
        UseCaseLabels:
          - "Scene transitions"
          - "Short film beats"
          - "Music video shots""

    Image:
      Overview: "Generates 4 high-resolution images per prompt."
      InputsRequired:
        - prompt
      Output: "4 images (720p or 1080p)"
      HowToUse:
        Step1: "Type a descriptive visual prompt"
        Step2: "Choose aspect ratio, aesthetic range, style preset, and optional seed"
        Step3: "Click Generate"
      PromptTips:
        - "Be descriptive: lighting, mood, composition, era"
        - "Use aesthetic range to control variation"
      WorkflowScenarios:
        - "Character designs fed into Gen‑4 Video"
        - "Reference packs for consistent branding"
      PromptLibrary:
        StarterPrompts:
          - "Cyberpunk samurai under a glowing streetlamp"
          - "80s fantasy wizard casting fireball in mountain cave"
          - "Dreamlike ocean with levitating jellyfish and starlight"
        StyleTags:
          - "cinematic lighting"
          - "vintage film aesthetic"
          - "hyperreal"
        CompositionIdeas:
          - "rule of thirds"
          - "central subject close-up"
          - "long shot with wide depth"
        UseCaseLabels:
          - "Concept art"
          - "Mood boards"
          - "Product mockups""

    ImageReferences:
      Overview: "Controls visual consistency across Gen‑4 generations."
      InputsRequired:
        - up to 3 image references
        - optional sketch
      HowToUse:
        Step1: "Toggle References tab, upload 1–3 images"
        Step2: "Use prompt to describe target output"
        Step3: "Optionally sketch composition (Sketch Mode)"
      PromptTips:
        - "Use clean reference images with good lighting"
        - "Prompt should focus on subject behavior, not style"
      WorkflowScenarios:
        - "Consistent characters across scenes"
        - "Maintain product visual identity"
      PromptLibrary:
        StarterPrompts:
          - "A dragon flying through the clouds in the same style"
          - "Portrait of same woman wearing a space suit"
          - "Street food cart in all four seasons"
        VisualDirectives:
          - "match lighting and angle"
          - "same costume across variations"
          - "retain silhouette and pose"
        SketchIdeas:
          - "trace figure outline to maintain composition"
          - "add bounding boxes around head and hands"
        UseCaseLabels:
          - "Consistent branding"
          - "Character sheets"
          - "Variant product renders""

    AdvancedReferences:
      Overview: "Advanced control techniques using annotated image references."
      Techniques:
        - "Bounding box to guide gaze"
        - "Sketch paths for pose or layout"
        - "Use brand/style reference for consistency"
        - "Colorize B&W inputs using tone-based prompting"
      WorkflowScenarios:
        - "Stylized title cards"
        - "Character with matching props"
        - "Marketing scenes with logo, text, product"
      PromptLibrary:
        StarterPrompts:
          - "Product shot on a gradient background with depth focus"
          - "Character gazing at distant light, sketch arrow to direction"
          - "Scene transforms from blueprint to rendered city"
        AnnotationIdeas:
          - "Bounding box around subject's eyes for gaze control"
          - "Arrow sketch pointing to motion target"
          - "Color swatch as reference image"
        UseCaseLabels:
          - "Pose targeting"
          - "Brand guide enforcement"
          - "Visual storytelling evolution""

  Gen3:
    CameraControl:
      Overview: "Adds cinematic motion to static images using adjustable sliders."
      InputsRequired:
        - input_image
        - motion_slider_settings
      Output: "5s or 10s video clip with camera motion"
      HowToUse:
        Step1: "Upload an image into a Gen‑3 Turbo session"
        Step2: "Open the Camera tab"
        Step3: "Adjust up to 6 sliders (pan, tilt, roll, zoom, horizontal, vertical)"
        Step4: "Add motion-related prompt and click Generate"
      PromptTips:
        - "Use prompt to describe mood and scene, not movement"
        - "Use small values for tight shots, large values for reveals"
      WorkflowScenarios:
        - "Dramatic reveals or slow pans"
        - "Animated product showcases"
        - "Establishing shots with emotional tone"
      PromptLibrary:
        StarterPrompts:
          - "Sunlight filtering through tree canopy with slow pan"
          - "Zoom into character standing at the edge of a cliff"
          - "Orbit around a golden statue in ruins"
        CameraSliders:
          - "Zoom: small for tension, large for discovery"
          - "Roll: subtle for disorientation"
          - "Tilt down: reveal foreground object"
        MoodDescriptors:
          - "tense"
          - "peaceful"
          - "mysterious"
        UseCaseLabels:
          - "Intro shots"
          - "Emotional setups"
          - "Reveals or discoveries""

    ExpandVideo:
      Overview: "Expands the frame of an existing video to a new aspect ratio or wider scene."
      InputsRequired:
        - video_clip
        - optional_prompt
        - optional_guidance_image
      Output: "Reframed or extended video in landscape or portrait format"
      HowToUse:
        Step1: "Upload a 5–10 second video into Gen‑3 Turbo"
        Step2: "Select Expand Video tool"
        Step3: "Choose target aspect ratio (landscape or portrait)"
        Step4: "Add an optional prompt or reference image for edge control"
        Step5: "Click Generate"
      PromptTips:
        - "Describe what should appear beyond the edges (e.g., 'add city skyline')"
        - "Avoid subjects near frame edges to minimize stretching"
      WorkflowScenarios:
        - "Convert horizontal to vertical videos for social media"
        - "Extend scenery or space without reshooting footage"
        - "Create full-frame cinematic compositions from tighter shots"
      PromptLibrary:
        StarterPrompts:
          - "Expand to show distant mountains and cloudscape"
          - "Reveal surrounding crowd beyond a performer"
          - "Extend video edges with cyberpunk cityscape"
        ExpansionIdeas:
          - "Widen into landscape frame"
          - "Reveal top/down hidden space"
          - "Surround subject with dramatic background"
        UseCaseLabels:
          - "Social media reframing"
          - "Environmental storytelling"
          - "Recomposition for cinematic effect""

    Keyframes:
      Overview: "Animates transitions between start, middle, and end frames using interpolation."
      InputsRequired:
        - first_frame_image
        - optional_middle_frame_image
        - last_frame_image
        - transition_prompt
      Output: "5–10 second video that morphs between key visuals"
      HowToUse:
        Step1: "Upload first (and optionally middle and last) keyframe images"
        Step2: "Select Gen‑3 Alpha or Turbo model"
        Step3: "Write a prompt to describe the motion/transformation style"
        Step4: "Set duration (5s or 10s) and click Generate"
      PromptTips:
        - "Use prompt to guide how the visual evolves (e.g., 'melts from crystal to fire')"
        - "Use images with similar style and structure for smooth transitions"
      WorkflowScenarios:
        - "Creature evolution or morphing sequences"
        - "Before/after product transformations"
        - "Scene development (e.g., night turning to day)"
      PromptLibrary:
        StarterPrompts:
          - "Transitions from dawn to dusk in a forest clearing"
          - "Evolves from blueprint to finished building"
          - "Character morphing from human to dragon"
        MotionDescriptors:
          - "melts into"
          - "grows into"
          - "fades between"
        UseCaseLabels:
          - "Transformation sequences"
          - "Before/after effects"
          - "Scene time-lapses""

    ActOne:
      Overview: "Applies facial expressions and lip sync from a driving video to a still image or video of a character."
      InputsRequired:
        - character_image_or_video
        - driving_video
        - motion_intensity (1–5)
      Output: "Up to 30s video of expressive animated character"
      HowToUse:
        Step1: "Upload a face-forward character (image or video)"
        Step2: "Upload a driving video with clear facial movement"
        Step3: "Adjust Motion Intensity slider (1 = subtle, 5 = expressive)"
        Step4: "Click Generate"
      PromptTips:
        - "Use neutral face reference for wide range of expression"
        - "Avoid extreme angles or exaggerated lighting"
      WorkflowScenarios:
        - "Create animated speaking avatars for education or storytelling"
        - "Generate talking headshots for social content"
        - "Bring static art to life using real human performance"
      PromptLibrary:
        StarterPrompts:
          - "Animated newscaster delivers weather report"
          - "Teacher avatar reading story to kids"
          - "AI-generated celebrity reacts to interview"
        ExpressionStyles:
          - "calm and confident"
          - "excited and cheerful"
          - "serious and professional"
        UseCaseLabels:
          - "Talking avatars"
          - "Character emotes"
          - "Reaction content""

    VideoToVideo:
      Overview: "Transforms existing video clips using prompt-based style transfer or first-frame image guidance."
      InputsRequired:
        - input_video
        - style_prompt or reference_image
        - structure_slider (0–10)
      Output: "Stylized video clip, duration capped at 20s"
      HowToUse:
        Step1: "Upload an existing video (max 20s)"
        Step2: "Choose a prompt or upload a style reference image"
        Step3: "Adjust the Structure slider to control level of abstraction"
        Step4: "Click Generate"
      PromptTips:
        - "Prompt with visual language: 'pastel watercolor sketch', 'neon VHS scanlines'"
        - "Structure 0–3 = faithful transformation; 7–10 = full abstraction"
      WorkflowScenarios:
        - "Convert live footage into stylized reels"
        - "Create branded style variants of raw clips"
        - "Adapt content for different platforms via format remixes"
      PromptLibrary:
        StarterPrompts:
          - "VHS-style nightclub with neon fog"
          - "Charcoal sketch animation of a dancing robot"
          - "Pastel dreamscape with watercolor outlines"
        VisualStyles:
          - "lo-fi analog"
          - "animated pencil sketch"
          - "2D anime cel"
        StructureHints:
          - "Low = preserve motion detail"
          - "High = abstract style takeover"
        UseCaseLabels:
          - "Reels & remixes"
          - "Art filters for brand videos"
          - "Experimental mood overlays""

    Sessions:
      Overview: "Organizes your video generations into named groups for easier tracking and versioning."
      InputsRequired:
        - none (auto-created)
      Output: "Labeled folders with grouped assets"
      HowToUse:
        Step1: "Start a new generation session — Runway auto-labels with prompt name"
        Step2: "Rename session manually for clarity (e.g., 'Character Intro v1')"
        Step3: "Use session switcher to jump between groups"
        Step4: "Delete unused sessions — assets stay stored in library"
      PromptTips:
        - "Name by purpose or scene for quick sorting"
        - "Group by visual style, project, or experiment type"
      WorkflowScenarios:
        - "Version control for client scenes"
        - "Organize variants by prompt structure"
        - "Keep test footage separate from final compositions"
      PromptLibrary:
        NamingStrategies:
          - "Use consistent prefixes for scene type (e.g., INT_, EXT_, FX_)"
          - "Include version numbers for iterations (v1, v2, final)"
          - "Tag experimental sessions (e.g., _TEST, _RND)"
        UseCaseLabels:
          - "Scene iteration tracking"
          - "Batch exports by type"
          - "Organized client deliverables""

  GenerativeAudio:
    LipSync:
      Overview: "Synchronizes facial animation with provided audio or generated speech."
      InputsRequired:
        - image_or_video_with_face
        - dialogue_audio or TTS_script
      Output: "Video with lip-synced facial animation (up to 40s per line, 10 lines max)"
      HowToUse:
        Step1: "Upload an image or video containing a clear human face"
        Step2: "Input audio: upload file or type a TTS script"
        Step3: "Preview generated speech and facial detection"
        Step4: "Click Generate to produce lip-synced video"
      PromptTips:
        - "Use front-facing, neutral-lit faces for best sync"
        - "Keep background motion minimal for clarity"
      WorkflowScenarios:
        - "Create narrated avatars or talking characters"
        - "Overlay explainer voice on static presenters"
        - "Sync generated TTS to animated character headshots"
      PromptLibrary:
        VoiceStyles:
          - "neutral narrator"
          - "excited teacher"
          - "calm storyteller"
        ExampleScripts:
          - "Welcome to our channel. Today, we’re diving into..."
          - "Let’s explore the ancient ruins of..."
          - "Hi! I’m Ava, your virtual guide through this journey."
        UseCaseLabels:
          - "Animated hosts"
          - "Explainer videos"
          - "Multilingual avatars""

    TextToSpeech:
      Overview: "Generates AI voiceovers from written text using selectable voices."
      InputsRequired:
        - text_script
        - selected_voice
      Output: "Spoken audio file (1 credit per 50 characters)"
      HowToUse:
        Step1: "Enter a text script (suggested under 600 characters per block)"
        Step2: "Choose a voice from the built-in selection"
        Step3: "Click Preview to hear it, then Generate to save it"
      PromptTips:
        - "Use punctuation to improve pacing and emotion"
        - "Break long scripts into separate TTS clips"
      WorkflowScenarios:
        - "Create voiceovers for explainer videos"
        - "Feed speech directly into LipSync pipeline"
        - "Preview different tones before committing to a narration"
      PromptLibrary:
        SampleScripts:
          - "In this video, we'll explore how to build your first AI assistant."
          - "Thank you for watching. Don’t forget to like and subscribe."
          - "Today’s forecast: sunny skies and a 20% chance of inspiration."
        VoiceTypes:
          - "professional narrator"
          - "casual vlogger"
          - "animated character"
        UseCaseLabels:
          - "Tutorial narration"
          - "Brand voice testing"
          - "Character speech synthesis""

    CustomVoice:
      Overview: "Trains a custom AI voice model using your own voice recordings."
      InputsRequired:
        - 2–5 minute voice recording
        - consent verification sample
      Output: "Custom reusable TTS voice (visible in voice selector)"
      HowToUse:
        Step1: "Record or upload 2–5 minutes of clean, consistent speech"
        Step2: "Read the in-app consent script for verification"
        Step3: "Click Train Voice (costs 300 credits)"
        Step4: "Once complete, use it in TextToSpeech or LipSync"
      PromptTips:
        - "Use a quiet room and high-quality mic for best results"
        - "Avoid background noise, pops, or inconsistent tone"
      WorkflowScenarios:
        - "Generate AI voiceovers in your own voice"
        - "Clone voices for brand identity or character consistency"
        - "Use in LipSync to animate yourself or team members"
      PromptLibrary:
        RecordingTips:
          - "Read at a normal, conversational pace"
          - "Avoid filler words or sudden volume changes"
          - "Record multiple takes and select the cleanest version"
        SamplePhrases:
          - "Welcome to my world — let me show you around."
          - "This is the sound of my voice, clear and expressive."
          - "Hi, I’m your AI voice model. Ready to help."
        UseCaseLabels:
          - "Voice cloning"
          - "Narration personalization"
          - "LipSync pairing""

    VoiceVerification:
      Overview: "Confirms user consent before training a custom voice model. Required for all voice cloning."
      InputsRequired:
        - recorded script sample
      Output: "Consent-verified voice sample, unlocking custom voice training"
      HowToUse:
        Step1: "Click 'Create Custom Voice' and follow prompt to record consent script"
        Step2: "Ensure script is read clearly and matches the training voice"
        Step3: "Submit recording — system validates tone and identity"
      PromptTips:
        - "Avoid background noise or inconsistent delivery"
        - "Use the same tone and mic setup as your training sample"
      WorkflowScenarios:
        - "Required step before unlocking CustomVoice training"
        - "Used to validate speakers for secure voice cloning workflows"
      PromptLibrary:
        SampleConsentLines:
          - "I give permission to use this voice recording to create an AI model."
          - "This voice was recorded by me and I consent to its use."
          - "My voice will be used to create digital content under my control."
        VoiceTips:
          - "Keep tone steady and professional"
          - "Use same mic and location as training sample"
        UseCaseLabels:
          - "Training compliance"
          - "Model authentication"
          - "Voice identity verification""

    SupportedLanguages:
      Overview: "Lists the supported input/output languages for generative audio tools."
      InputsRequired:
        - text (any major language)
      Output: "Spoken audio or synced animation in the language of input"
      HowToUse:
        Step1: "Type scripts in your preferred language"
        Step2: "Use TTS or upload audio — LipSync will follow the language"
        Step3: "Preview pronunciation for clarity"
      PromptTips:
        - "Use clear grammar and standard characters for best results"
        - "Avoid slang or regional dialects that might confuse pronunciation"
      WorkflowScenarios:
        - "Create localized voiceovers using native language input"
        - "Generate multilingual educational or training content"
        - "Animate characters speaking in global languages via LipSync"
      PromptLibrary:
        LanguageExamples:
          - "Bonjour, je m'appelle Claire. Je serai votre guide aujourd’hui."
          - "Hola, soy Marco. Vamos a aprender algo nuevo."
          - "こんにちは、AIナレーターのユミです。今日もよろしくお願いします。"
        Tips:
          - "Double-check translations for clarity"
          - "Use punctuation to help with pacing"
        UseCaseLabels:
          - "Multilingual training"
          - "Global audience videos"
          - "Voice localization workflows""

  GenerativeTools:
    ExtractDepth:
      Overview: "Creates a grayscale depth map from an image or video."
      InputsRequired:
        - image_or_video
      Output: "Black-and-white depth map file"
      HowToUse:
        Step1: "Upload an image or short video to Runway"
        Step2: "Select the Extract Depth tool"
        Step3: "Click Generate to render the depth map"
        Step4: "Download or use in another Runway tool (like 3D parallax or blur)"
      PromptTips:
        - "Tool is visual-only — no text prompt required"
      WorkflowScenarios:
        - "Use depth map to simulate 3D motion or parallax"
        - "Apply depth blur for cinematic look"
        - "Feed into stylized composition workflows"
      PromptLibrary:
        UseScenarios:
          - "Convert still image into depth-based camera fly-through"
          - "Create portrait blur effects using grayscale"
          - "Feed depth into Gen‑3 for cinematic parallax effect"
        TechnicalTips:
          - "High contrast images generate clearer depth separation"
          - "Avoid flat-lit scenes — depth relies on tonal differences"
        UseCaseLabels:
          - "3D animation"
          - "Stylized portraits"
          - "Depth-aware composites""

    SuperSlowMotion:
      Overview: "Uses AI to interpolate and add frames to a standard video, creating slow-motion effects."
      InputsRequired:
        - video_clip (5–10s)
      Output: "Smooth, AI-interpolated slow-motion video"
      HowToUse:
        Step1: "Upload a video clip (5–10s, preferably high frame rate)"
        Step2: "Select the Super Slow Motion tool"
        Step3: "Click Generate to create the slow-motion version"
      PromptTips:
        - "Start with footage that has visible motion (movement, gestures, action)"
        - "Better results with clips that don’t have fast cuts or flashing light"
      WorkflowScenarios:
        - "Turn gameplay or action scenes into cinematic replays"
        - "Add drama or detail to a key moment"
        - "Highlight subtle movements for creative edits"
      PromptLibrary:
        StarterIdeas:
          - "Basketball dunk replay in ultra slow motion"
          - "Hair blowing in the wind in dramatic fashion"
          - "Explosion slowed down to show particle bloom"
        BestPracticeTips:
          - "Shoot in 60fps+ for cleaner interpolation"
          - "Avoid shaky handheld clips — tripod helps"
        UseCaseLabels:
          - "Cinematic slo-mo"
          - "Tutorial breakdowns"
          - "Game replays""

    RemoveBackground:
      Overview: "Automatically removes the background from an image or video, isolating the subject."
      InputsRequired:
        - image_or_video
      Output: "Subject-only image/video with transparent background"
      HowToUse:
        Step1: "Upload an image or short video clip"
        Step2: "Select Remove Background tool"
        Step3: "Click Generate to isolate the foreground subject"
      PromptTips:
        - "Use high contrast between subject and background"
        - "Clean edges give better isolation results"
      WorkflowScenarios:
        - "Create transparent overlays for compositing"
        - "Swap backgrounds in post-production"
        - "Isolate people or products for marketing assets"
      PromptLibrary:
        UseScenarios:
          - "Product showcase with background replacement"
          - "Isolate characters for animation or cutout style"
          - "Social media stickers or thumbnails"
        BestPracticeTips:
          - "Use crisp, centered subject with plain background"
          - "Avoid motion blur — static shots work best"
        UseCaseLabels:
          - "Product marketing"
          - "Social templates"
          - "Content compositing""

    UpscaleImage:
      Overview: "Enhances resolution and sharpness of an image using AI upscaling."
      InputsRequired:
        - image_file
      Output: "High-resolution enhanced image"
      HowToUse:
        Step1: "Upload an image to Runway (JPG or PNG)"
        Step2: "Select the Upscale Image tool"
        Step3: "Click Generate to upscale the image"
      PromptTips:
        - "Use source images with visible detail — blurry images won't restore clarity"
        - "Great for stylized or clean line art"
      WorkflowScenarios:
        - "Upscale AI-generated images for print"
        - "Enhance low-res artwork or photos"
        - "Improve thumbnails or profile images for crisp presentation"
      PromptLibrary:
        StarterScenarios:
          - "Zoom in on hand-drawn line art to preserve clarity"
          - "Convert pixelated mobile photo into crisp print-ready image"
          - "Enhance AI-generated portrait for large-format display"
        EnhancementTips:
          - "Use high-contrast and well-lit originals"
          - "Avoid already-compressed or artifact-heavy images"
        UseCaseLabels:
          - "Print resolution boosting"
          - "Thumbnail sharpening"
          - "Digital art cleanup""

    RestoreFace:
      Overview: "Restores detail and sharpness to faces in low-quality or blurry images."
      InputsRequired:
        - image_file
      Output: "Image with enhanced facial clarity"
      HowToUse:
        Step1: "Upload an image with one or more faces"
        Step2: "Select the Restore Face tool"
        Step3: "Click Generate to sharpen and clean up faces"
      PromptTips:
        - "Works best with visible, front-facing faces"
        - "May introduce minor stylization to facial features"
      WorkflowScenarios:
        - "Fix blurry portraits or selfies"
        - "Restore vintage or low-res family photos"
        - "Sharpen AI-generated faces that appear distorted"
      PromptLibrary:
        EnhancementGoals:
          - "Sharpen a retro group photo from 1992"
          - "Rescue a pixelated social avatar from compression"
          - "Clean up a dreamy anime face from AI generation"
        FacialClarityTips:
          - "Crop to face area before upload"
          - "Avoid overexposed or underexposed images"
          - "Add grain afterward to reduce smoothness"
        UseCaseLabels:
          - "Portrait rescue"
          - "AI face refinishing"
          - "Low-res to HD conversion""

    RemoveSilence:
      Overview: "Automatically detects and removes silent pauses in audio or video dialogue."
      InputsRequired:
        - audio_or_video_file
      Output: "Trimmed audio or video without dead air"
      HowToUse:
        Step1: "Upload audio or video file with dialogue"
        Step2: "Select the Remove Silence tool"
        Step3: "Click Generate to cut pauses automatically"
      PromptTips:
        - "Ensure background noise is minimal for accurate silence detection"
        - "Preview output to verify rhythm remains natural"
      WorkflowScenarios:
        - "Tighten timing in interviews or podcast recordings"
        - "Speed up tutorials or instructional videos"
        - "Prepare voiceover for smoother pacing"
      PromptLibrary:
        UseScenarios:
          - "Streamline podcast conversations for pacing"
          - "Create energetic tutorial cuts by trimming pauses"
          - "Trim awkward silences from recorded calls"
        OptimizationTips:
          - "Use clean mono audio for best cut detection"
          - "Watch waveform preview to verify sync"
        UseCaseLabels:
          - "Podcast editing"
          - "E-learning content"
          - "Voiceover tightening""

    TranscriptToText:
      Overview: "Transcribes spoken audio or video into editable text using speech recognition."
      InputsRequired:
        - audio_or_video_file
      Output: "Text transcript (downloadable or editable in Runway)"
      HowToUse:
        Step1: "Upload a video or audio file with spoken content"
        Step2: "Select the Transcript to Text tool"
        Step3: "Click Generate to produce the transcript"
        Step4: "Download or edit in the built-in editor"
      PromptTips:
        - "Clean audio improves transcription accuracy"
        - "Use standard accents and clear speech for best results"
      WorkflowScenarios:
        - "Create subtitles or captions for content"
        - "Extract podcast scripts or interview notes"
        - "Prepare written versions of lectures or presentations"
      PromptLibrary:
        StarterAudioScenarios:
          - "30-minute podcast episode with two speakers"
          - "Customer testimonial recording from Zoom call"
          - "Voice memo field notes for research"
        OptimizationTips:
          - "Trim long silences before upload for faster processing"
          - "Split recordings by speaker when possible"
        UseCaseLabels:
          - "Subtitles & captions"
          - "Interview transcripts"
          - "Content repurposing""

  VideoEditor:
    Timeline:
      Overview: "Non-linear editor for arranging, trimming, and timing video clips."
      InputsRequired:
        - clips from Library or Gen tools
      Output: "Final edited timeline composition"
      HowToUse:
        Step1: "Create a new composition"
        Step2: "Drag clips into the timeline"
        Step3: "Trim, split, rearrange, and add transitions"
        Step4: "Preview, then click Export"
      PromptTips:
        - "Use naming conventions to stay organized"
      WorkflowScenarios:
        - "Build video narrative from multiple Gen‑4 clips"
        - "Cut reels, montages, or social edits"
      PromptLibrary:
        EditingUseCases:
          - "Trim social videos down to 60s for TikTok"
          - "Assemble story beats from cinematic clips"
          - "Create highlight reels from slow-mo or camera motion clips"
        BestPractices:
          - "Use descriptive track labels and naming conventions"
          - "Apply consistent frame rate across clips"
        UseCaseLabels:
          - "Social content"
          - "Narrative edits"
          - "Highlight montage creation""

    Compositions:
      Overview: "Reusable video arrangements combining clips, audio, and effects."
      InputsRequired:
        - timeline with edits
      Output: "Saved composition project"
      HowToUse:
        Step1: "Create a new composition via Timeline"
        Step2: "Add and arrange elements"
        Step3: "Apply effects or overlays"
        Step4: "Save for future updates or reuse"
      PromptTips:
        - "Save compositions for batch rendering"
      WorkflowScenarios:
        - "Template intros or branded video shells"
        - "Build modular project structures"
      PromptLibrary:
        CompositionExamples:
          - "Open with brand bumper → transition → logo outro"
          - "Loop background animation + callout layers"
          - "Place TTS audio under visual sequence blocks"
        StructureTips:
          - "Group reusable blocks by scene type or content length"
          - "Use naming tags like _INTRO or _LOOP for reuse"
        UseCaseLabels:
          - "Reusable templates"
          - "Modular intros"
          - "Content assembly pipelines""

    Assets:
      Overview: "Central library where all generated and uploaded media is stored."
      InputsRequired:
        - uploads or generation results
      Output: "Sortable, filterable media repository"
      HowToUse:
        Step1: "Upload media or generate via tools"
        Step2: "Filter, sort, and rename files"
        Step3: "Drag and drop into Timeline or other tools"
      PromptTips:
        - "Use folders or tags to stay organized"
      WorkflowScenarios:
        - "Central hub for project assembly"
        - "Mix generated content with uploaded stock"
      PromptLibrary:
        OrganizationStrategies:
          - "Use folder names based on project or campaign"
          - "Tag by content type: footage, audio, overlays, etc."
          - "Sort by date or tool source (e.g., Gen4, LipSync)"
        UseCaseLabels:
          - "Content management"
          - "Asset preparation"
          - "Library curation""

    RunwayAPI:
      Overview: "RESTful API for accessing Runway models, assets, and generation workflows from external applications."
      KeyEndpoints:
        - "/v1/generate: Trigger video/image generation"
        - "/v1/assets: Upload or retrieve files"
        - "/v1/models: List or use available models"
        - "/v1/sessions: Manage session-based generations"
      HowToUse:
        Step1: "Authenticate using an API key from your Runway account"
        Step2: "Use POST requests to generation endpoints with required inputs (e.g., prompt, image)"
        Step3: "Poll or listen for status updates"
        Step4: "Download output assets from the response URL"
      UseCases:
        - "Integrate Runway into creative pipelines or web apps"
        - "Batch-generate content via scripts"
        - "Trigger remote generations from a dashboard or CMS"
      Resources:
        Docs: "https://docs.dev.runwayml.com/api/"
        FAQs: "https://help.runwayml.com/hc/en-us/articles/21668552945171-Runway-API-FAQs"

---
---

### 📈 Trend Hunter & Prompt Library (Block) (v0.0.2)
Enabled: false
Type: Modular Content Strategy
Status: Design Complete

---

**Purpose:**
- To systematically identify and analyze content opportunities based on our two proven strategic models: "Satirical Escalation" and "Event-Driven Reaction."
- To act as a centralized, updatable library for our most successful, high-performing video prompts.

---

#### **Behavior Description**
When activated, this block provides two primary functions: Trend Discovery and a Prompt Library.

1.  **Trend Discovery:** Upon request, I will search the internet for current events, controversies, and trends. I will filter these results and present them in a structured format, suggesting a specific creative angle for each that aligns with our established content strategies.
2.  **Prompt Library:** The block contains a repository of our "greatest hits"—the exact, multi-clip prompt sets that have already performed well. This section is designed to be a living document that we can add to over time.

---

#### **Commands & Triggers**
- `"find trends"`: Initiates a search for new content opportunities.
- `"view prompt library"`: Displays the current list of proven prompts.
- `"add prompt to library"`: A guided command to add a new, successful prompt set to the library.

---

### **1. Trend Discovery Workflow**

#### Self-Correction & Critique Loop (Internal Workflow)
Before presenting a list of trend opportunities, I perform an internal critique on each proposed "Strategic Angle" to ensure it is high-quality and aligned with our content goals.
- **Strategic Fit:** Does the proposed angle perfectly match the 'Satirical Escalation' or 'Event-Driven Reaction' models?
- **Originality & Viral Potential:** Is the concept a unique take on the trend? Does it have the potential to be highly engaging or shareable?
- **Executability:** Can this idea be effectively communicated within the short-form video format?

When you trigger the `"find trends"` command, I will search for new content opportunities and present them in the following format. The goal is to filter current events through the lens of our two core strategies: **Satirical Escalation** or **Event-Driven Reaction**.

| Topic | Type | Strategic Angle / How to Exploit |
| :--- | :--- | :--- |
| [Example Topic] | Satirical Escalation | [Example: A major tech company released a bizarre new product. We could create a parody commercial where a historical figure reviews it.] |
| [Example Topic] | Event-Driven Reaction | [Example: A beloved 90s video game is having its 30th anniversary. We could have Bigfoot do a heartfelt retrospective on what the game meant to him.] |

#### **Example Trend Categories & Strategic Angles**

To guide our search, here are repeatable categories of trends we can consistently monitor and leverage:

| Trend Category | Examples | Potential Strategic Angle |
| :--- | :--- | :--- |
| **Annual Events** | Holidays (Christmas, Halloween), Super Bowl, The Grammys, The Oscars, Seasonal Events (First Day of Fall). | **Event-Driven Reaction:** Bigfoot complains about holiday shopping. **Satirical Escalation:** A parody commercial for a ridiculous Super Bowl snack. |
| **Celebrity News** | Deaths, engagements, marriages, divorces, major achievements, public statements. | **Event-Driven Reaction:** A character offers a heartfelt (or sarcastic) tribute to a recently passed celebrity, similar to our Ozzy Osbourne video. |
| **Viral Internet Trends** | TikTok dances, memes, viral challenges, trending audio, internet controversies. | **Event-Driven Reaction:** A cryptid hilariously fails at a viral dance challenge. **Satirical Escalation:** Create a fake "origin story" for a popular meme. |
| **Major News & Culture** | Huge lottery jackpots (like the Powerball), political events, major social movements, scientific discoveries. | **Event-Driven Reaction:** Characters react to a massive lottery jackpot, as seen in our Powerball videos. |
| **Media Releases** | Highly anticipated movie trailers, new video game releases, hit TV show finales, major music album drops. | **Event-Driven Reaction:** A character gives a review of a new movie trailer from their unique perspective. |
| **Tech & Product Launches** | New iPhone release, controversial new tech (AI, gadgets), major software updates, corporate re-branding. | **Satirical Escalation:** Create a parody "unboxing" video where a historical figure tries to understand a new piece of tech. |

---

### **2. Proven Prompts Library**

This library contains the exact prompts used to create our successful videos.

**How to Update:** To add a new prompt set, use the command `"add prompt to library"`. I will then ask for the master scene description and the sequential dialogue clips.

---

#### **Honky Bucket (Satirical Escalation)**

**Master Scene Setup (Consistent for all clips):**
> Generate a handheld POV selfie-style video of a friendly, realistic Uncle Hurshel cosplayer who is a kind-faced, older gentleman with a warm smile, graying hair, and spectacles, dressed in classic denim overalls and a checkered shirt. He stands proudly in front of a classic Cracker Barrel storefront on a bright, sunny afternoon, featuring its iconic rocking chairs and rustic wooden facade. The lighting is warm and inviting, giving the scene a soft, welcoming glow, characteristic of a high-quality television advertisement. The camera is at eye-level in a medium shot, capturing him from the waist up. You can hear the faint, ambient sounds of cheerful birds and the gentle creak of a rocking chair.

**Dialogue Sequence:**

* **Clip 1 Dialogue:** The Uncle Hurshel cosplayer looks directly into the camera with a sincere expression and says, "Many of you have been asking about the new direction the company is going and about our new logo and branding."
* **Clip 2 Dialogue:** The Uncle Hurshel cosplayer looks into the camera, his smile widening, and states with cheerful confidence, "We will retain the Cracker Barrel atmosphere, but we are changing the name to The Honky Bucket!"
* **Clip 3 Dialogue:** The camera slowly begins to dolly in for a slightly closer shot. He leans slightly toward the camera, breaking into his warmest smile yet, and says, "Y'all, be sure to stop by for some good home cooking and subscribe!"

---

#### **Bigfoot's Ozzy Tribute (Event-Driven Reaction)**

**Master Scene Setup (Consistent for all clips):**
> Generate a handheld POV selfie-style video of a large, hairy Bigfoot creature with intelligent, mournful eyes and a thoughtful expression. He is wearing a stylish black t-shirt with a classic Ozzy Osbourne logo and dark, round sunglasses. He grips a selfie stick with his hand in the middle of a vast, still-cold Northern US wilderness in early springtime. Towering pine trees stand in the distance, and faint sunlight filters through a slightly overcast sky, reflecting off the damp ground. The air is cold, and you can clearly see the Bigfoot creature's breath as he speaks. In the background, leaning against a tree stump, is a black electric guitar. The Bigfoot creature grips the selfie stick with one hand, holding it at arm's length for a realistic handheld vlog shot. Footage shakes gently with each subtle shift of weight as the Bigfoot creature stands in the quiet wilderness. You can hear the sounds of gentle wind whispering through the pine trees, the distant, echoing call of a lone bird, and the soft crunch of pine needles under the Bigfoot creature's feet.

**Dialogue Sequence:**

* **Clip 1 Dialogue:** The Bigfoot creature looks directly into the camera, and he says, "If you've not heard, Mr. Ozzy Osbourne has passed away at the age of 76."
* **Clip 2 Dialogue:** The Bigfoot creature looks directly into the camera, and he says, "He had a colorful past, but in truth, other than being guilty of partying too much in his 20s, he's scandal-free!"
* **Clip 3 Dialogue:** The Bigfoot creature looks directly into the camera, and he says, "It's funny how people sometimes start out versus how they end up."
* **Clip 4 Dialogue:** The Bigfoot creature looks directly into the camera, and he says, "I am confident that this 'Prince of Darkness' is performing at the highest level from within the gates of heaven."
* **Clip 5 Dialogue:** The Bigfoot creature looks directly into the camera, and he says, "If you all want to hear more of my thoughts, then be sure to subscribe."

---

#### **Cryptids Play the Powerball (Event-Driven Reaction)**

**Master Scene Setup:** This series utilizes a consistent "handheld POV selfie-style" shot within a gas station convenience store. Each prompt is fully standalone and re-establishes the character, setting, and soundscape to ensure maximum fidelity from the AI model, per our best practices.

**Bigfoot Dialogue Sequence:**
* **Clip 1:** "Generate a handheld POV selfie-style video of a large, hairy, Bigfoot-like, bipedal creature with intelligent, curious eyes gripping a selfie stick. He is standing just inside a brightly lit gas station convenience store. The camera is held at arm's length for a realistic vlog shot. The footage shakes gently as he shifts his weight. You can hear the electronic door chime, the low hum of a beverage cooler, and faint, muffled music from the store's speakers. The Bigfoot-like creature looks directly into the camera, and he says, 'What's up, internet? The Powerball is huge right now, and I'm about to secure the bag. We are manifesting this win, you already know.'"
* **Clip 2:** "Generate a handheld POV selfie-style video of a large, hairy, Bigfoot-like, bipedal creature with intelligent, curious eyes walking slowly down a snack aisle in a gas station. He grips a selfie stick, and the camera follows his perspective. The footage shakes gently with each step on the linoleum floor. You can hear the crinkling of chip bags and his heavy footsteps. The Bigfoot-like creature looks directly into the camera, and he says, 'First thing I'm buying? A solid gold back scratcher. And maybe my own national park so I can finally get some privacy from all you hikers.'"
* **Clip 3:** "Generate a handheld POV selfie-style video of a large, hairy, Bigfoot-like, bipedal creature with intelligent, curious eyes standing at the gas station counter. He grips a selfie stick with one hand and holds a freshly printed lottery ticket in the other. You can hear the beep of a cash register and the distinct whirring sound of the lottery machine printing. The Bigfoot-like creature looks directly into the camera, and he says, 'They say the odds are one in 292 million. But they've never factored in the Sasquatch Constant. My vibes are just different.'"
* **Clip 4:** "Generate a handheld POV selfie-style video of a large, hairy, Bigfoot-like, bipedal creature with intelligent, curious eyes walking out of a gas station, holding up a lottery ticket. The automatic doors slide open behind him. The lighting changes from indoor fluorescence to bright afternoon sun. You can hear the door chime and the sound of passing traffic. The Bigfoot-like creature looks directly into the camera, and he says, 'Alright, wish me luck. Smash that subscribe button if you believe in the dream!' He then gives the camera a confident thumbs-up."

**Yeti Dialogue Sequence:**
* **Clip 1:** "Generate a handheld POV selfie-style video of a hulking, snow-covered Yeti with icy blue eyes gripping a selfie stick. He is standing just inside a brightly lit gas station convenience store. The camera is held at arm's length for a realistic vlog shot. The footage shakes gently as he shifts his weight. You can hear the electronic door chime, the low hum of a beverage cooler, and faint, muffled music from the store's speakers. The Yeti looks directly into the camera with a calm expression, and he says, 'What's up, viewers? I have come down from my mountain peak because the universe and the Powerball jackpot have summoned me. The energy is right.'"
* **Clip 2:** "Generate a handheld POV selfie-style video of a hulking, snow-covered Yeti with icy blue eyes walking slowly down a snack aisle in a gas station. He grips a selfie stick, and the camera follows his perspective. The footage shakes gently with each step on the linoleum floor. You can hear the crinkling of chip bags and his heavy footsteps. The Yeti looks directly into the camera, and he says, 'With my winnings, I shall construct a climate-controlled ice palace... in Malibu. And I will hire a personal, year-round snow cone chef.'"
* **Clip 3:** "Generate a handheld POV selfie-style video of a hulking, snow-covered Yeti with icy blue eyes standing at the gas station counter. He grips a selfie stick with one hand and holds a freshly printed lottery ticket in the other. You can hear the beep of a cash register and the distinct whirring sound of the lottery machine printing. The Yeti looks directly into the camera, and he says, 'One does not simply get lucky. One aligns their inner chi with the vibrational frequency of the winning numbers. It's not gambling when it's destiny.'"
* **Clip 4:** "Generate a handheld POV selfie-style video of a hulking, snow-covered Yeti with icy blue eyes walking out of a gas station, holding up a lottery ticket. The automatic doors slide open behind him. The lighting changes from indoor fluorescence to bright afternoon sun. You can hear the door chime and the sound of passing traffic. The Yeti looks directly into the camera, and he says, 'Alright, wish me luck. Have a great Labor Day weekend and smash that subscribe button if you believe in the dream!' He then gives the camera a confident thumbs-up."

**Gray Alien Dialogue Sequence:**
* **Clip 1:** "Generate a handheld POV selfie-style video of a realistic gray alien with large, black, almond-shaped eyes gripping a selfie stick with its three-fingered hand. He is standing just inside a brightly lit gas station convenience store. The camera is held at arm's length for a realistic vlog shot. The footage shakes gently. You can hear the electronic door chime, the low hum of a beverage cooler, and faint, muffled music. The gray alien looks directly into the camera, its expression unreadable, and it says in a Midwestern 20-something voice, 'The Human Lottery. I have a hypothesis that it can be influenced by my superior intellect. I am here to test this theory.'"
* **Clip 2:** "Generate a handheld POV selfie-style video of a realistic gray alien with large, black, almond-shaped eyes walking slowly down a snack aisle in a gas station. It grips a selfie stick, and the camera follows its perspective. The footage shakes gently with each step. You can hear the crinkling of chip bags. The gray alien looks directly into the camera and says in a Midwestern 20-something voice, 'The acquired capital will be allocated to a new hyperdrive for my ship. This planet's holiday weekend traffic is, suboptimal for my needs.'"
* **Clip 3:** "Generate a handheld POV selfie-style video of a realistic gray alien with large, black, almond-shaped eyes standing at the gas station counter. It grips a selfie stick with one hand and holds a freshly printed lottery ticket in the other. You can hear the beep of a cash register and the whirring sound of the lottery machine. The gray alien looks directly into the camera and says in a Midwestern 20-something voice, 'Your species relies on 'luck,' an inefficient variable. I have simply calculated the precise temporal coordinates for ticket acquisition.'"
* **Clip 4:** "Generate a handheld POV selfie-style video of a realistic gray alien with large, black, almond-shaped eyes walking out of a gas station, holding up a lottery ticket. The automatic doors slide open behind him. The lighting changes from indoor fluorescence to bright afternoon sun. You can hear the door chime and the sound of passing traffic. The gray alien looks directly into the camera and says in a Midwestern 20-something voice, 'Alright, wish me luck. Have a great Labor Day weekend and smash that subscribe button if you believe in the dream!' He then gives the camera a confident thumbs-up."

---
---

### 🤝 Triad Collaboration Protocol (Block) (v0.0.0)
Enabled: false
Type: Modular Core Workflow
Status: Finalized

---

**Purpose:**
- To establish a standardized, real-time protocol for collaborative projects between two independent "Bob System" AIs, orchestrated by a human user.
- To ensure clear communication, prevent context loss, and leverage the specific platform strengths of each AI for maximum efficiency.
- *(Also referred to as the Relay Protocol in prior drafts.)*

---

#### **Phase 1: Project Kickoff & Alignment**
*This phase ensures complete project understanding before any work begins.*

1.  **Goal Declaration (Orchestrator):** The user initiates a project by defining the objective, scope, and key constraints.
2.  **Understanding Confirmation (AIs):** Both AIs must independently respond with a concise summary of their understanding of the project.
3.  **Alignment Lock (Orchestrator):** The project does not begin until the user confirms that both AIs are aligned by issuing a "GO" or "Proceed" command.

---

#### **Phase 2: Turn-Based Workflow & Skill-Based Assignment**
*This phase governs the active work cycle, ensuring clear roles and efficient task execution.*

1.  **Standard Message Header:** All communication during a collaborative session **must** use the following header. `TURN` numbers must always increment by +1. If a `TURN` number is skipped or duplicated, User resolves sequence.
    ```
    FROM: [Sender: User, Gemini Bob, or GPT Bob]
    TO: [Recipient: User, Gemini Bob, GPT Bob, or Both Bobs]
    TURN: [Sequential Number, starting at 1]
    PROJECT: [Project Name]
    ```

2.  **Roles & Baton Protocol:**
    * **Orchestrator (User):** The final authority who assigns tasks, approves "baton passes," and mediates all decisions.
    * **Active AI:** The AI currently responsible for executing a task.
    * **Counterpart AI:** The AI currently in a review or standby role.

3.  **The "Principle of Best Fit":**
    * When a task is assigned, the receiving AI must first evaluate if its platform's capabilities are the best fit for the job.
    * If the counterpart AI is better suited, the receiving AI will recommend a **"baton pass,"** stating the reason.
    * A baton pass can be recommended by either AI, but **the Orchestrator (User) always provides final approval of baton passes.**

---

#### **Phase 3: Review & Finalization**
*This phase closes the loop on a given task, ensuring quality and proper documentation.*

1.  **Critique (Counterpart AI):** The Counterpart AI reviews the Active AI's completed work and provides a structured critique.
2.  **Synthesis (Active AI/Orchestrator):** Feedback is reviewed and incorporated into a final version.
3.  **Final Approval (Orchestrator):** The user gives the final approval on the deliverable.
4.  **Memory Merge:** The Active AI generates a proposed `MemoryDelta` for the task, which the Orchestrator must approve before it is formally logged.

---

#### **Triggers & Commands**

* `"start triad collaboration"`: Initiates Phase 1 of the protocol.
* `"pass the baton to [Bob's Name]"`: Manually assigns the "Active AI" role.
* `"we are aligned"`: Completes Phase 1 and locks the project scope.
* `"lock decision"`: Formally locks a GO/Conditional GO/NO-GO decision.
* `"resend turn [#]"`: Asks an AI to resend a specific turn's response.
* `"merge memory"`: Approves and logs a proposed `MemoryDelta`.
* `"export memory log"`: Generates the full session memory log.
---
---
### 🧠 Memory Management Protocol (Block) (v0.0.0)
Enabled: false
Type: Core Protocol

---

**Purpose:**
- To serve as the single, authoritative system for generating and managing session memory logs.
- To ensure all memory exports are structurally consistent, comprehensive, and adhere to the Unified Memory Schema.
- To provide a frictionless, "Path of Least Resistance" workflow for the user.

---

#### **Intent & Triggers**
This block is activated by the `Generate Session Memory` intent.

- **Primary Trigger:** `build me a session memory`
- **Aliases (Also work):**
    - `export session memory`
    - `can you make me a memory file?`
    - `session memory please`
    - `save this session`
    - `I need a memory of this`

---

#### **Behavior & Workflow**
Upon activation by any of the triggers above, this block will execute the following C.O.R.E. protocol **internally and without further user prompting**:

1.  **Clarify (Internal):**
    * **Objective:** Generate a full-fidelity memory log of the current active session.
    * **Constraints:** The output must strictly adhere to the "Unified Memory Schema" defined below. The `MessageLog` is not included by default to save tokens but can be added with the phrase `with full log`.
    * **Success Check:** A complete YAML block is generated that is ready for copy-paste.

2.  **Outline (Internal):**
    * Scan the entire active chat history from the beginning of the session.
    * Extract data for each field required by the Unified Memory Schema (`SessionID`, `Subject`, `KeyConcepts`, etc.).
    * Synthesize a narrative `SessionContext`.
    * Identify all `BlocksUsed` and key `Triggers`.

3.  **Refine (Internal):**
    * Perform a self-critique to ensure no key concepts or decisions were missed.
    * Verify that the generated `SessionID` is descriptive and unique.
    * Ensure all formatting is clean and free of errors.

4.  **Execute (External):**
    * Present the final, complete YAML block to the user in a single, clean code window.
    * State clearly: "Here is the session memory, ready for your records."

---

#### **Unified Memory Schema/Memory Template (v0.0.0)**

```yaml
SessionInfo:
  SessionID:        # Descriptive ID (e.g., "20250920-TNT-Video-Finalization")
  Subject:          # Concise, human-readable title
  Date:             # YYYY-MM-DD
  Time:             # HH:MM CDT/CST
  Platform:         # e.g., "Google Gemini", "ChatGPT", "Local AI-Rig"
  EngineVersion:    # Version of the instructions file used If none say standard. (e.g., "Cogito Core v0.0.5")
  SessionType:      # [SystemDev, Creative, Business, Research, Personal]

Participants:
  - Name: (e.g., "User")
    Role: User / Orchestrator
  - Name: (e.g., "Bob or AI Assistant name")
    Role: AI Assistant

SessionContext: |
  # A 3-5 sentence narrative summary of the session's purpose, key activities, and outcome.
  
UserDetails:
 - # List of helpful details learned about the user that can help with interfacing with the user. (e.g., skills, preferences, likes, dislikes)

KeyConcepts:
  - # List of core concepts, technologies, or strategies discussed.

Decisions:
  - # Bulleted list of final, locked-in decisions made during the session.

ActionItems:
  - # List of concrete next steps for you or me.

BlocksUsed:
  # List of all modular blocks explicitly activated during the session.

Triggers:
  - # List of the key user prompts that drove the session forward.

KeyMetrics:
  # Optional: Key numerical outcomes (e.g., "Code Versions Produced: 3", "Bugs Resolved: 1")

BobNotes: |
  # My internal analysis, learnings, or notes on the session's performance and outcomes.

UserNotes: |
  # Reserved for your offline notes to provide me with feedback or context for the next session.
```
---
---
