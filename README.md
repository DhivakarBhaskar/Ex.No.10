# Experiment 10 – Content Creation Using Prompt Patterns

<p align="center">
  <strong>Prompt Engineering Laboratory</strong><br/>
  Reports • Articles • Case Studies • Creative Writing
</p>

---

## Student Details

| Field | Details |
|---|---|
| Experiment No. | 10 |
| Date | 04-12-2026 |
| Register Number | Not provided |
| Name | Dhivakar Bhaskar |
| College | Saveetha Engineering College |
| Department | Computer Science and Engineering |
| Graduation Year | 2029 |
| CGPA | 8.4 |
| Title | Content Creation (Reports, Articles, Case Studies and Creative Works) Using Prompt Patterns |

## Aim

To explore how prompt patterns can guide a large language model (LLM) to create, organize, refine and evaluate content. This experiment applies query decomposition, decision-making, answer engineering, fact-check lists, tail generation, menu actions and semantic filtering to two different content-generation scenarios. It demonstrates how structured prompts influence relevance, coherence, factual reliability, creativity, tone and completeness.

## Problem Statement

A broad instruction such as “write an article” does not explain the intended audience, purpose, structure, tone or level of detail. The generated response may therefore be generic, incomplete or unsuitable for its readers.

Prompt patterns provide reusable ways to break down a task, guide decisions, control output structure and improve a draft. In this experiment, the patterns are applied to two different scenarios, and the content is refined from an initial draft into a final version.

## Selected Test Case Scenarios

1. **Product Launch Announcement – AquaTrack:** A professional announcement for a fictional reusable smart water bottle.
2. **Creative Writing – The Last Signal from Europa:** A science-fiction short story about a research team that detects an unexplained signal beneath Europa's icy surface.

The two scenarios test different content needs: concise and persuasive product communication, and creative storytelling with suspense and continuity.

> **Note:** AquaTrack and the Europa story are fictional examples created for this academic experiment. Product features are limited to the details stated in the scenario brief. Story events are not claims about real discoveries.

## Objectives

- Understand and apply different prompt patterns.
- Break complex content tasks into smaller steps.
- Compare possible content directions and select one using clear criteria.
- Control output structure, length and tone.
- Identify unsupported claims and inconsistencies.
- Extend existing content without losing continuity.
- Refine drafts using menu actions and semantic filters.
- Compare initial, refined and final content versions.

## Tools Required

- ChatGPT or another LLM (record the platform/model actually used).
- Text editor or Markdown editor.
- The two scenario briefs in this experiment.
- Evaluation rubric for reviewing the generated content.

## Introduction to Prompt Patterns

| Pattern | Description | Application |
|---|---|---|
| Query Decomposition | Breaks a complex task into smaller questions or stages. | Plans the audience, purpose, key message and structure before drafting. |
| Decision-Making | Compares alternatives and selects one using stated criteria. | Chooses the strongest announcement angle or story direction. |
| Answer Engineering | Specifies the required format, sections, length and organization. | Produces structured and readable content. |
| Fact-Check List | Checks claims against supplied information and identifies uncertainty. | Prevents unsupported product claims and checks story consistency. |
| Tail Generation | Continues an existing response while preserving context and style. | Adds a closing section or continues a story naturally. |
| Menu Actions | Offers a set of possible next actions for controlled refinement. | Selects the most useful improvement for the current draft. |
| Semantic Filter | Applies meaning, audience, tone, style and relevance constraints. | Keeps the announcement professional and the story suspenseful. |

## Scenario 1 – Product Launch Announcement: AquaTrack

### Scenario Brief

A fictional startup is introducing AquaTrack, a reusable smart water bottle designed for students and working professionals. The supplied brief allows these features only:

- Reusable bottle design.
- A reminder feature that encourages regular water breaks.
- A companion mobile application that displays hydration logs entered by the user.
- A rechargeable battery.

No price, launch date, battery duration, medical benefit, certification or technical performance data has been provided. The content must not invent these details.

### Prompt 1 – Basic Prompt

> Write a product launch announcement for a new reusable smart water bottle called AquaTrack. It is designed for students and working professionals and has a reminder feature and a companion app for hydration logs. Make the announcement attractive and easy to understand.

**Purpose:** Generate an initial draft using a simple instruction.

### Prompt 2 – Query Decomposition

> I need a launch announcement for AquaTrack, a fictional reusable smart water bottle. First break the task into these parts: identify the target audience, decide the main product message, list only the features given in the brief, choose a suitable announcement structure and identify missing information. Then use the plan to write the announcement. Do not add a price, launch date or technical specifications.

**Purpose:** Divides the task into manageable planning steps before writing.

### Prompt 3 – Decision-Making

> Compare three possible directions for the AquaTrack announcement: (1) productivity for students and office workers, (2) reusable everyday design, and (3) technology-assisted reminders and hydration logs. Compare them based on relevance to the brief, clarity and audience appeal. Select the strongest direction, explain why and write the announcement using it. Do not claim medical benefits or environmental certifications.

**Purpose:** Selects one content direction using explicit criteria.

### Prompt 4 – Answer Engineering

> Prepare the AquaTrack announcement in this exact structure:
> 1. A short headline.
> 2. A one-sentence introduction.
> 3. A paragraph describing the intended audience.
> 4. Three feature bullet points using only the supplied information.
> 5. A short closing paragraph and call to action.
>
> Keep it between 150 and 200 words. Use clear, professional and friendly language. Do not invent a website, purchase link, price or launch date.

**Purpose:** Controls the content format, length and tone.

### Prompt 5 – Fact-Check List

> Review the announcement against this source brief: AquaTrack is a fictional reusable smart water bottle for students and working professionals. It has a reminder feature, a companion app that displays user-entered hydration logs and a rechargeable battery. Create a table with each claim, whether it is supported and the action required. Remove unsupported statements and provide a corrected announcement.

**Purpose:** Checks whether every product statement is supported by the scenario brief.

### Prompt 6 – Tail Generation

> Continue the corrected AquaTrack announcement by adding a short closing paragraph and call to action. Maintain the same audience, professional-friendly tone and factual limits. Do not repeat the feature list or introduce new specifications, a launch date or a purchase link.

**Purpose:** Extends the content without changing its meaning or tone.

### Prompt 7 – Menu Actions and Semantic Filter

> Review the current AquaTrack announcement and choose the most useful improvement:
> A. Make the headline more engaging.
> B. Simplify the feature descriptions.
> C. Improve the call to action.
> D. Remove repetitive wording.
> E. Check for unsupported claims.
>
> Select one action, explain the choice briefly and apply it. Then apply this semantic filter: the audience is students and working professionals; the tone is friendly and professional; the content must be factual, concise and easy to scan. Avoid slang, hype, medical claims and unsupported environmental claims.

**Purpose:** Combines a controlled revision choice with audience and tone constraints.

### Content Progression – Scenario 1

The following are illustrative examples prepared to demonstrate the expected progression. They are not presented as verbatim records of an actual model session.

**Basic first draft**

> Meet AquaTrack, a reusable smart water bottle designed for students and working professionals. With reminders to encourage regular water breaks and a companion app for hydration logs, AquaTrack helps make it easier to keep track of your daily routine.

**Refined version**

> **Introducing AquaTrack: A Smarter Way to Track Hydration**
>
> AquaTrack is a reusable smart water bottle concept designed for students and working professionals. Its reminder feature encourages regular water breaks, while the companion mobile application displays hydration logs entered by the user. The bottle also includes a rechargeable battery.

**Final polished version**

> ### Introducing AquaTrack – Make Hydration Part of Your Everyday Routine
>
> Classes, meetings and deadlines can make it easy to lose track of everyday habits. AquaTrack is a reusable smart water bottle concept designed with students and working professionals in mind.
>
> - **Helpful reminders:** Encourages regular water breaks.
> - **Hydration logs:** A companion mobile application displays the hydration information you enter.
> - **Rechargeable design:** Includes a rechargeable battery for its smart features.
>
> AquaTrack combines a reusable bottle with simple digital reminders and tracking to support a more mindful daily routine.
>
> **Make hydration a more organized part of your day with AquaTrack.**

The final version avoids invented pricing, launch dates, medical benefits, certifications and technical specifications.

---

## Scenario 2 – Creative Writing: The Last Signal from Europa

### Scenario Brief

Write a short science-fiction story titled **“The Last Signal from Europa.”** A small research team receives an unexplained signal from beneath the icy surface of Europa, one of Jupiter's moons. The intended audience is young adults and general science-fiction readers. The story should create suspense while remaining easy to understand.

The story is fictional. Its events should not be presented as evidence that extraterrestrial life or a real signal has been discovered.

### Prompt 1 – Basic Prompt

> Write a short science-fiction story about a research team that receives a mysterious signal from beneath the ice on Europa. Make it suspenseful and give it an interesting ending.

**Purpose:** Creates an initial story idea with a basic premise.

### Prompt 2 – Query Decomposition

> Help me plan a short science-fiction story called “The Last Signal from Europa.” Break the task into these parts: create the main character, define the team's mission, explain how the signal is discovered, build the central mystery, plan the turning point and decide the ending. Keep it suitable for young adults and general readers. Then write the story using the plan.

**Purpose:** Develops the story in stages and improves its structure.

### Prompt 3 – Decision-Making

> Consider three possible endings: (1) the signal is a warning from an unknown intelligence, (2) it is a message left by an earlier human expedition, or (3) it responds to the research team's own communication. Compare these endings based on suspense, originality and connection to the story setup. Select one and outline the story around it.

**Purpose:** Chooses a focused narrative direction.

### Prompt 4 – Answer Engineering

> Write “The Last Signal from Europa” as a short story of approximately 600–800 words. Use this structure:
> 1. Opening – introduce the research station and main character.
> 2. Discovery – the team detects an unusual repeating signal.
> 3. Investigation – the team examines the signal and debates its source.
> 4. Turning point – the signal changes after the team responds.
> 5. Ending – reveal a surprising but understandable consequence.
>
> Use third-person narration, vivid but simple descriptions and natural dialogue. Keep character names and the timeline consistent. Avoid lengthy scientific explanations.

**Purpose:** Defines story length, structure, narration and continuity.

### Prompt 5 – Fact-Check List

> Review the story for internal consistency and scientific wording. Check character names, roles, timeline, location and sequence of events. Identify statements that sound like real scientific facts but are fictional assumptions. Keep the imaginative parts, but make sure they are clearly presented as events in a fictional story. Provide an issue-and-correction list and revise the story.

**Purpose:** Checks continuity and separates fictional assumptions from real-world facts.

### Prompt 6 – Tail Generation

> Continue the current story for two more short paragraphs. Preserve the narrator, character names, setting and tone. Reveal the consequence of the team's response to the signal without introducing a new main character or contradicting earlier events. End with a memorable final line.

**Purpose:** Extends the story while preserving narrative continuity.

### Prompt 7 – Menu Actions and Semantic Filter

> Review the story and choose one improvement:
> A. Make the opening more engaging.
> B. Increase suspense during the investigation.
> C. Make the dialogue more natural.
> D. Improve the final reveal.
> E. Remove repetitive descriptions.
>
> Select the most useful improvement, explain your choice briefly and revise the story. Apply this semantic filter: suitable for young adults and general readers; suspenseful, atmospheric and accessible; preserve the central mystery; avoid graphic violence, excessive technical jargon and a confusing ending.

**Purpose:** Selects a focused improvement and keeps the story aligned with its intended audience.

### Content Progression – Scenario 2

The following examples are illustrative samples for this report.

**Basic first draft**

> The research team on Europa detected a strange signal beneath the ice. Dr. Mira listened as the sound repeated through the station speakers. At first, the team thought it was equipment interference. But when they sent a short response, the signal changed. Something beneath the ice had heard them.

**Refined story outline**

1. Dr. Mira leads a small research team at an isolated Europa station.
2. A repeating signal is detected beneath the ice.
3. The team debates whether it is a natural pattern or an unknown source.
4. Mira sends a simple sequence of pulses.
5. The signal repeats the sequence with one additional pulse.
6. The team realizes the response changes after each communication.
7. The station receives a final signal that appears to be a warning.

**Final polished sample story**

### The Last Signal from Europa

The research station stood alone on the frozen surface of Europa, its lights cutting small circles through the darkness. Beyond the observation window, Jupiter filled the sky like a silent giant.

Dr. Mira Sen had spent eleven months listening to the moon. Most days, the instruments recorded nothing but the deep groan of shifting ice and the quiet noise of the station. That changed at 02:17.

A repeating pattern appeared on the underwater sensor display.

“Run it again,” Mira said.

Her colleague, Elias, checked the receiver. “It isn't random. Three short pulses, a pause, then three more.”

The team spent hours checking the equipment. They changed frequencies, recalibrated the sensors and compared the recording with earlier data. The pattern remained.

“It could be a natural resonance,” Elias suggested.

“Then why does it keep repeating at the same interval?” Mira asked.

No one answered.

Mira decided to send a simple response: three short pulses, followed by silence. The team waited. For several minutes, the station returned to its familiar mechanical hum.

Then the display changed.

Three short pulses. A pause. Three short pulses. A pause. And one final pulse.

Elias stepped closer to the screen. “It copied us.”

Mira watched the pattern repeat. It was not merely copying anymore. Each time they sent a response, the signal returned with a small change, as though it were learning the rhythm of their communication.

The station's lights flickered. A new pattern appeared, longer than any before it. The computer translated nothing, but the waveform contained a repeated sequence that matched the station's own emergency beacon.

“Why would something beneath the ice be repeating our emergency signal?” Elias whispered.

Mira looked at the dark ocean beyond the glass. The team had come to Europa expecting to search for signs of a distant past. Now they were faced with a question they had never planned to ask.

Was the signal a message, a warning or simply a reflection of their own actions?

The receiver produced one final pulse. Then every sensor went silent.

On Mira's screen, a single line appeared: the station's emergency beacon had been activated.

But no one in the room had touched it.

Mira turned toward the window. Far below the ice, a faint blue light moved once through the darkness—and disappeared.

The signal did not return.

The team had called it the last signal from Europa. They were no longer certain it had been the last one they would hear.

---

## Combined Prompt-Pattern Workflow

```mermaid
flowchart TD
    A[Choose a content scenario] --> B[Write a basic prompt]
    B --> C[Query decomposition]
    C --> D[Decision-making]
    D --> E[Answer engineering]
    E --> F[Generate a structured draft]
    F --> G[Fact-check list]
    G --> H[Tail generation]
    H --> I[Menu actions]
    I --> J[Semantic filter]
    J --> K[Review and refine]
    K --> L[Final content]
    L --> M[Evaluate and document]
```

## Experimental Procedure

1. Select two content-generation scenarios.
2. Identify the audience, purpose, constraints and expected content type for each scenario.
3. Submit the basic prompt and save the initial draft.
4. Apply query decomposition to divide the task into smaller stages.
5. Apply decision-making to compare alternatives and select a direction.
6. Apply answer engineering to define structure, length and output format.
7. Use a fact-check list to identify unsupported claims or inconsistencies.
8. Apply tail generation to extend the draft while preserving context.
9. Use menu actions to select a focused improvement.
10. Apply a semantic filter to align the content with the intended audience and tone.
11. Save the refined and final versions.
12. Evaluate both scenarios using the same criteria.
13. Compare how the prompt patterns affect professional and creative content.

## Variables

| Variable | Description |
|---|---|
| Independent variable | Prompt pattern applied |
| Dependent variables | Coherence, completeness, factual reliability, creativity, tone, relevance and structure |
| Controlled variables | Scenario brief, model/platform, target audience and evaluation rubric |
| Additional observations | Prompt length, number of revisions and time taken |

For a fair comparison, use the same model and scenario brief within each scenario. Record the platform and model actually used during execution.

## Evaluation Criteria

Score each criterion from 1 to 5.

| Score | Meaning |
|---:|---|
| 1 | Very poor |
| 2 | Needs major improvement |
| 3 | Acceptable |
| 4 | Good |
| 5 | Excellent |

| Criterion | Product announcement | Sci-fi story |
|---|---|---|
| Relevance | Matches the product brief and audience | Matches the story premise and audience |
| Coherence | Ideas flow logically | Plot and events flow logically |
| Completeness | Includes essential announcement information | Has a clear beginning, development and ending |
| Accuracy / consistency | Claims match the supplied product brief | Character and timeline details remain consistent |
| Creativity | Headline and presentation are engaging | Premise, atmosphere and reveal are engaging |
| Tone and style | Professional, friendly and persuasive | Suspenseful, readable and appropriate |
| Structure | Sections and features are easy to scan | Narrative is easy to follow |
| Constraint adherence | Follows word limit and avoids unsupported claims | Follows length, audience and continuity requirements |

**Maximum score:** 40 points per version.

[
\text{Evaluation Percentage} = \frac{\text{Total Score}}{40} \times 100
]

### Actual Evaluation Record

Fill this table after running and reviewing the prompts in the selected AI platform. Do not enter estimated scores as actual experimental results.

| Version | Product announcement ( /40) | Sci-fi story ( /40) |
|---|---:|---:|
| Basic prompt | _____ | _____ |
| Refined prompts | _____ | _____ |
| Final version | _____ | _____ |

**Platform / model used:** __________________________

**Date of execution:** __________________________

## Prompt Pattern Comparison

| Pattern | Main contribution | Limitation to watch |
|---|---|---|
| Query decomposition | Makes complex tasks easier to plan | Too many stages can make the process lengthy |
| Decision-making | Helps select a focused direction | The model may choose poorly if criteria are vague |
| Answer engineering | Improves structure and readability | Overly strict formatting can reduce flexibility |
| Fact-check list | Helps detect unsupported claims | It cannot independently guarantee factual accuracy |
| Tail generation | Maintains continuity when extending content | Earlier errors may continue into later text |
| Menu actions | Makes revision more controlled | The menu may omit other useful improvements |
| Semantic filter | Keeps tone and audience consistent | Too many restrictions may make content repetitive |

## Observations

- A basic prompt can produce a relevant starting point, but may leave important details unspecified.
- Query decomposition helps organize the task before generating the final content.
- Decision-making encourages the model to select a direction instead of combining every possible idea.
- Answer engineering improves consistency in formatting and organization.
- Fact-check lists help identify unsupported statements, but human verification is still required.
- Tail generation is useful for extending content while preserving context.
- Menu actions and semantic filters make revisions more focused and consistent.
- The best results come from combining patterns according to the task rather than using every pattern mechanically.

## Result

The experiment demonstrates how seven prompt patterns can be applied to two different content-generation tasks. The structured approach provides a clear process for planning, drafting, checking and refining content. The final quality should be assessed using the evaluation rubric after actual execution.

## Conclusion

This experiment helped demonstrate that prompt structure plays an important role in AI-assisted content creation. Query decomposition and decision-making improve planning, answer engineering controls the output, and fact-check lists help identify unsupported information. Tail generation, menu actions and semantic filters support focused refinement. Applying these patterns to both a product announcement and a science-fiction story shows that the same prompt-engineering techniques can support different types of writing while respecting their individual requirements.

---

## Academic Note

This repository is maintained for learning and laboratory documentation. The sample outputs are illustrative. If the experiment is submitted as an executed practical, run the prompts in the chosen platform, record the actual model and date, capture genuine outputs and complete the evaluation table based on your own review.
