# AGENTS.md — Game Museum

This file provides project-specific instructions for AI coding assistants and contributors.
Read it before changing code, generating files, suggesting architecture, or implementing a feature.

---

## 1. Project at a glance

**Project:** Game Museum  
**Submission deadline:** 15 December 2026  
**Planning date:** 24 November 2026  
**Time constraint:** The team has other high-stakes university projects. Prefer small, testable implementations and avoid unnecessary scope.

The project is an interactive video game museum built around physical game cases and gaming controllers. Visitors use a tangible TUIO object to navigate a radial pie menu, explore game information and trailers, compare controller generations, and interact with augmented-reality game characters.

The project must satisfy both:
1. The original museum interaction requirements, adapted to video games.
2. The additional HCI grading criteria listed in this file.

Do not remove a requirement simply because it is difficult. Instead, identify the smallest honest implementation that can be demonstrated and explain any limitations.

### Physical objects available

- Xbox 360 controller
- Xbox One controller
- PlayStation 3 controller
- PlayStation 4 controller
- PlayStation 5 controller
- Nintendo Switch 1 Joy-Cons
- Nintendo Switch 2 controllers
- Physical video-game CD boxes/cases
- A physical tangible object with a TUIO marker for the pie selector

### Technologies selected by the team

- Python
- OpenCV
- YOLO
- MediaPipe or another suitable library for hand/body/face landmarks
- Java sockets
- Unity
- C#
- TUIO
- Vuforia

Do not replace the team's selected technologies or introduce a new framework without explaining why and obtaining team agreement.

---

## 2. Core visitor experience

The intended end-to-end experience is:

1. A visitor enters the museum application and selects a language.
2. The visitor uses the physical TUIO tangible object to navigate a radial pie menu.
3. The visitor selects a game.
4. The application displays the game's description and historical information.
5. The visitor scrolls through the information and can play the game's trailer.
6. The visitor can access a game-related activity, puzzle, or quiz.
7. YOLO detects physical game cases and controllers and identifies the relevant category/model.
8. The application displays information about the detected game/controller.
9. The application can compare controller generations:
   - Xbox 360 vs Xbox One
   - PS3 vs PS4 vs PS5
   - Switch 1 vs Switch 2
10. Vuforia recognizes selected game-box image targets and displays the corresponding 3D game character.
11. Multiple compatible characters can be displayed together and perform a combined animation.
12. Visitor profile, context awareness, face identification, facial-expression monitoring, and gaze tracking support the HCI requirements.

The exact game titles, characters, compatible character pairs, gesture vocabulary, and content are team decisions. Do not invent a final selection when editing the project; check the existing data and ask the team when needed.

### Media requirement

- Include game trailers.
- Prepare short educational/scientific videos of approximately 50 seconds about gaming history, console generations, and technological developments.
- **The 12-year-old cartoon/narrative requirement has been removed.**
- Age selection may remain as visitor-profile information. It does not imply a child-oriented narrative.

---

## 3. Required project areas

### A. Interactive Game Museum

The application must support:

- Museum interaction flow.
- TUIO-controlled radial pie menu.
- Game information and descriptions.
- Scrollable game details.
- Game trailer/video playback.
- Game-related interactive activity.
- Game-related puzzle.
- Interactive quiz.
- English/Arabic language selection.
- Visitor profile fields, including age and nationality where implemented.
- Controller generation comparisons.
- Last-visit information.
- Context-aware content loading.
- Investigation/implementation of the feature called **“Magic View”** in the original notes. Its exact meaning is not yet confirmed; do not invent what it means.

### B. Markerless detection and interaction

The system must investigate/implement:

- YOLO detection of physical game boxes.
- YOLO detection and classification of the available controller models/generations.
- Hand gesture recognition.
- Communication of detections and interaction events to the Unity application.
- Trajectory classification for:
  - Skeleton
  - Object
  - Laser

Do not assume that a generic pretrained YOLO model can distinguish every controller generation or identify every game title. Verify it with the actual project objects. Use a project-specific labeled dataset or an additional classification step if necessary.

### C. AR and gestures

The system must support:

- Vuforia setup in Unity.
- Game-box image targets.
- AR character display when a target is detected.
- Object/target tracking so the AR object remains anchored to the target.
- Target loss and reacquisition handling.
- Character animations.
- Multiple characters where supported.
- Combined animations for compatible characters.
- Gesture-triggered AR interactions.

---

## 4. Grading criteria — do not overlook these

The rubric total is **15 base marks + 2 bonus marks = 17 marks**.

| Grading item | Marks | Expected demonstrable evidence |
|---|---:|---|
| Display AR Object | 1 | A 3D character appears when the corresponding game-box target is detected. |
| Object Tracking | 1 | The AR object remains anchored to the tracked target as it moves; target loss/reacquisition is handled. |
| CRUD Content based on the context | 2 | Demonstrate Create, Read, Update, and Delete for content, and show context-dependent content loading. |
| Applying context awareness service (scenario) | 1 | Demonstrate a complete scenario where the current context changes and the application adapts. |
| Classifying trajectories (Skeleton/Object/Laser) | 1 | Demonstrate or classify the required Skeleton, Object, and Laser trajectory types. Confirm the expected interpretation with the instructor. |
| Face Identification | 1 | Identify a returning test visitor and associate the identification with a visitor profile. |
| Facial Expressions monitor | 1 | Show facial-expression classifications/monitoring over time. Treat outputs as estimates, not facts about a person's internal emotional state. |
| Gaze Tracking reports or hits | 2 | Record gaze hits for interface areas and produce a report. |
| Evaluation Experiment | 2 | Conduct a planned experiment with participants and retain the collected data. |
| Writing Results | 2 | Write methodology, results, analysis, and limitations. |
| Evaluation Feedback | 1 | Collect and summarize participant feedback. |
| Bonus enrich idea | 2 | Proposed idea: interactive gaming evolution timeline. Only implement after base criteria are under control. |

**Important:** A feature is not complete just because code exists. It must be testable and have evidence suitable for a demonstration or report.

---

## 5. Four-person ownership

Use this ownership map to avoid duplicate implementations and unclear responsibility. The owner is responsible for delivery; supporting members help with integration.

### Person 1 — Main Unity museum interface and TUIO

**Owns:**
- Main Unity museum scene and navigation.
- TUIO communication in Unity.
- Tangible radial pie selector.
- Menu selection and confirmation.
- Game information and scrollable details.
- Trailer/video playback.
- English/Arabic interface selection.
- Quiz, puzzle, and interactive-activity screens.
- Controller comparison screens using shared content data.
- Displaying object-detection and context events.
- Integrating Person 3's AR module.

**Main technologies:** Unity, C#, TUIO.

### Person 2 — Computer vision and HCI tracking

**Owns:**
- OpenCV camera pipeline.
- YOLO game-case detection.
- YOLO controller detection/classification.
- Dataset collection and annotation using the actual physical objects.
- Hand gesture recognition.
- Skeleton trajectory capture.
- Physical-object trajectory capture.
- Laser trajectory investigation/implementation, depending on available hardware and instructor interpretation.
- Face identification proof of concept.
- Facial-expression monitoring proof of concept.
- Gaze estimation and gaze-hit data.
- Sending detection/tracking events to the integration layer.

**Main technologies:** Python, OpenCV, YOLO, MediaPipe or equivalent.

### Person 3 — AR and Vuforia

**Owns:**
- Vuforia configuration in Unity.
- Game-box image targets.
- AR character association and display.
- Object tracking and target-loss behavior.
- Character positioning and animation.
- Multiple character display.
- Combined animation for compatible characters.
- Gesture-triggered AR actions using events supplied by Person 2.

**Main technologies:** Unity, C#, Vuforia, 3D assets/animation.

### Person 4 — Content, context, sockets, reporting, and evaluation

**Owns:**
- Shared game/controller catalogue and content structure.
- Game descriptions, history, platforms, generations, and trailer references.
- Controller generation comparisons.
- CRUD operations for content.
- Context-awareness service and demonstration scenario.
- Visitor profile data and last-visit information.
- Java socket component and message protocol.
- Receiving/routing Python events to Unity.
- Gaze-hit storage and reporting.
- Evaluation experiment coordination.
- Feedback questionnaire and collection.
- Evaluation data organization and results write-up.
- Coordinating the unresolved “Magic View” requirement.

**Main technologies:** Java sockets, data storage, Python/Unity integration as needed.

### Shared responsibilities

All four members must:
- Test the full visitor journey.
- Review integration changes.
- Help conduct the evaluation experiment.
- Contribute to the final report and demonstration.
- Communicate blockers early.

Do not change these ownership boundaries silently. If a task is moved, update this file or the team's task tracker.

---

## 6. Architecture and integration boundaries

Use the simplest architecture that fits the current repository. Do not introduce extra services, frameworks, databases, or abstractions without a concrete need.

### Responsibilities of each technology

- **TUIO:** Tracks the tangible selector used to navigate the pie menu. It communicates with Unity.
- **YOLO:** Detects and identifies physical game cases and controllers without requiring a marker.
- **OpenCV:** Provides the camera/frame-processing pipeline.
- **MediaPipe or equivalent:** Provides hand/body/face landmarks or gesture-related input where selected.
- **Java sockets:** Carries events/data between the Python computer-vision side and Unity application.
- **Unity/C#:** Main application, UI, interactions, and AR scene hosting.
- **Vuforia:** Tracks game-box image targets for AR placement.

These technologies are not interchangeable. Do not use YOLO as a substitute for Vuforia image-target tracking or TUIO tangible interaction.

### Suggested event flow

1. Person 2's Python module detects an object, gesture, trajectory, or gaze event.
2. Python sends a structured event through the agreed socket protocol.
3. Person 4's Java component receives/routes the event.
4. Unity receives the event.
5. Person 1's UI updates the museum experience.
6. Person 3's AR module uses Vuforia target tracking for AR placement. Vuforia tracking can run inside Unity independently of the Python-to-Java event flow.
7. TUIO sends tangible-selector input to Unity.

### Suggested event examples

These are examples, not a finalized protocol. Inspect the existing code and agree on exact names, fields, types, and framing before implementing.

Object detected:

```json
{
  "event": "object_detected",
  "object_type": "controller",
  "object_name": "Xbox 360",
  "confidence": 0.94
}
```

Game detected:

```json
{
  "event": "object_detected",
  "object_type": "game",
  "object_name": "Call of Duty"
}
```

Gesture detected:

```json
{
  "event": "gesture_detected",
  "gesture": "pointing",
  "action": "select"
}
```

Trajectory update:

```json
{
  "event": "trajectory_update",
  "trajectory_type": "skeleton",
  "tracking_id": "visitor_hand_1",
  "x": 0.42,
  "y": 0.63
}
```

Gaze hit:

```json
{
  "event": "gaze_hit",
  "area": "game_details",
  "duration_ms": 1200
}
```

A simple newline-delimited JSON protocol over TCP is a possible starting point. Do not assume it is already implemented. Confirm message framing, connection direction, ports, serialization, and error handling with the team.

---

## 7. Shared data expectations

The game/controller catalogue should be a shared source of truth. Do not create conflicting hardcoded copies in multiple modules.

A game record may need fields such as:
- Stable game ID
- Title
- Description
- Historical information
- Platform/generation
- Trailer reference/path
- Educational-video reference/path where relevant
- Vuforia target identifier
- Associated character identifier
- Relevant tags/context

A controller record may need:
- Stable controller ID
- Display name
- Platform
- Generation
- Description
- Features/improvements
- Comparison group

A visitor profile may need:
- Stable profile ID
- Language preference
- Nationality selection
- Age or age group, if required
- Face-identification reference/embedding, if implemented and approved
- Last-visit information

Do not add sensitive personal fields without a clear project requirement. Avoid storing raw face images when a safer representation is sufficient. Follow participant consent and university requirements.

Use the existing repository's data model if one exists. The examples above are guidance, not a demand to create a particular database schema.

---

## 8. HCI evaluation requirements

The team must evaluate the actual museum interaction, not just describe a planned evaluation.

Suggested participant tasks:
1. Select a game using the TUIO pie selector.
2. Find and read a game's information.
3. Play a game trailer.
4. Present a controller and identify its generation.
5. Compare two controller generations.
6. Display a character using AR.
7. Bring compatible characters together to trigger an animation.

Potential measures:
- Task completion rate
- Task completion time
- Interaction errors
- Successful/failed detection events
- Successful/failed gesture events
- Gaze hits for defined interface areas
- Participant feedback

Required evaluation outputs:
- Experiment objective and methodology
- Participant count (do not disclose identities)
- Task descriptions
- Collected data
- Results and charts/tables where useful
- Interpretation and limitations
- Feedback questionnaire and summary

Do not fabricate participants, measurements, gaze hits, survey responses, or results. If a measurement was not collected, state that clearly.

Obtain consent before collecting face, expression, or gaze data. Explain the purpose of collection, use test profiles where possible, and avoid exposing participant identities in code, logs, screenshots, or the report.

---

## 9. Deadline and prioritization

The deadline is **15 December 2026**. The team also has other high-stakes university projects.

Use these priorities:

1. **Base grading requirements:** Every base rubric item needs a demonstrable implementation and evidence.
2. **End-to-end museum flow:** TUIO selection, game details, trailer, YOLO controller/game detection, Vuforia AR.
3. **Evaluation:** Plan early, collect participant data before the final days, and write actual results.
4. **Bonus feature:** The gaming evolution timeline is optional and must not jeopardize base marks.

Suggested schedule:
- **24–26 November:** Scope freeze; basic proof of concept from all four members.
- **27 November–3 December:** Build the main graded features.
- **4–9 December:** Integration and participant evaluation.
- **10–13 December:** Results, documentation, critical fixes, rehearsal.
- **14 December:** Final buffer; no new features.
- **15 December:** Submission.

The schedule is a planning guide, not a reason to claim unfinished work is complete. If the team is behind, report the blocker and agree on the smallest honest demonstration that still addresses the grading criterion.

---

## 10. Instructions for AI coding assistants

AI assistants must act as careful collaborators, not autonomous project owners.

### Before making changes

1. Read this `AGENTS.md`.
2. Inspect the repository structure and relevant files.
3. Identify the language, framework, package versions, conventions, and existing architecture.
4. Check whether the requested feature already exists.
5. Identify the owning team member from Section 5.
6. State the planned small change before a multi-file or architectural edit.
7. Ask a concise question only when an essential project decision is genuinely missing. Otherwise, make the smallest reasonable change and clearly state assumptions.

Do not assume the repository matches a tutorial or generated project template.

### When writing or modifying code

- Prefer small, focused changes over rewrites.
- Preserve existing working behavior and APIs unless a change is required.
- Follow the repository's existing naming, formatting, file layout, and error-handling conventions.
- Do not rename folders, classes, methods, event names, or message fields without checking callers and coordinating with the team.
- Do not generate a second implementation of a system that already exists.
- Do not replace a selected technology just because another library is more familiar.
- Do not add dependencies without explaining why they are needed.
- Do not add packages, plugins, assets, or services that cannot be installed or used in the team's environment.
- Do not hardcode secrets, credentials, API keys, machine-specific absolute paths, or personal data.
- Keep configuration separate from application logic when appropriate.
- Handle camera-not-found, target-lost, socket-disconnected, malformed-message, and missing-content cases where relevant.
- Avoid blocking the Unity main thread with camera, network, or long-running processing work.
- Ensure background-thread results are safely passed to Unity's main thread before changing Unity objects/UI.
- Avoid sending an event every frame if a state-change or throttled event is sufficient.
- Keep model inference and UI rendering responsibilities separate.
- Add comments for non-obvious decisions, not for every line.

### When using AI-generated code

- Treat generated code as unverified until it is built and tested.
- Verify library names, APIs, namespaces, method signatures, and supported versions against the project's installed packages/documentation.
- Never invent a library method or claim a command was tested when it was not.
- Do not paste large code blocks blindly. Explain where each file belongs and how it connects to the existing code.
- Avoid unnecessary abstractions and overengineering; the deadline is close.
- Do not use a code generator to overwrite project files without first inspecting them and preserving existing work.

### Before finishing a coding task

1. List every file changed or created.
2. Explain what the change does.
3. Explain how to run or test it.
4. Run the relevant build, tests, lint, or a focused manual check when tools are available.
5. Report exact test commands and whether they passed.
6. Disclose anything not tested, any assumptions, and any known limitations.
7. Include any integration event/schema changes that other members need to know.

Never say “it works” merely because code was written. Say whether it was built, run, and tested.

### When the user asks for learning help

The team has a short deadline and members have different skill levels:
- Explain only the concepts needed for the next implementation step.
- Prefer a small working exercise over a long generic course.
- Explain why a dependency or design choice is needed.
- Do not hide important concepts behind unexplained code.
- Do not encourage copying code without understanding or testing it.

### When the user asks for debugging

- Ask for or inspect the full relevant error and surrounding code.
- Identify the likely root cause before suggesting edits.
- Avoid changing unrelated files.
- Give a minimal reproduction or verification step where practical.
- Do not assume a warning is the cause of a failure without evidence.

### When the user asks for architecture advice

- Respect the chosen stack and four-person ownership.
- Prefer the simplest solution that satisfies the rubric.
- Explain the integration impact on other modules.
- Identify risks and dependencies.
- Do not introduce microservices, cloud infrastructure, a new database, or another framework unless a concrete requirement justifies it.

---

## 11. Completion checklist for every feature

A feature is ready to be marked complete only when:

- [ ] The implementation exists in the correct module.
- [ ] It runs in the team's actual environment.
- [ ] Its inputs and outputs are understood.
- [ ] Error/empty/lost-input behavior is handled where applicable.
- [ ] It has been tested with the actual project objects or a clearly identified test fixture.
- [ ] Its integration with other modules has been verified where required.
- [ ] The team knows how to demonstrate it.
- [ ] Evidence has been saved if it is a grading requirement.
- [ ] Any limitations are documented honestly.

Do not mark a task complete because a tutorial was followed or a code sample was generated.

---

## 12. Questions that must be confirmed rather than guessed

The following details are unresolved. AI assistants must preserve them as open questions until the team/instructor confirms them:

- Exact meaning and expected implementation of “Magic View”.
- Whether Skeleton, Object, and Laser trajectories each require a physical live demonstration.
- Whether laser-pointer hardware is available and required.
- Whether webcam-based gaze estimation is accepted or dedicated eye-tracking hardware is expected.
- Whether CRUD requires a database/admin interface in addition to context-based display.
- Required participant count and any specific evaluation protocol.
- Whether particular face-identification/facial-expression methods are mandated.
- Which game titles, characters, image targets, and combined character animations will be used.
- Exact socket topology, ports, message framing, and event schema until agreed by the team.

If a requirement is ambiguous, do not silently redefine it. State what is known, what is uncertain, and what needs confirmation.

---

## 13. Final project principle

Build the smallest reliable system that honestly demonstrates every required grading item and one connected Game Museum experience.

Protect time for the team's other high-stakes projects. Avoid unnecessary rewrites, custom model training, speculative features, and last-minute architecture changes.

**Inspect first. Make small changes. Test what you claim. Document integration. Do not fabricate results.**
