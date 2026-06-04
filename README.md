# RP Model Evaluation Criteria

## Instruction Following

The model should follow the preset, character card, response format, restrictions, style, and scene constraints.

The goal isn't mechanically copying the character sheet. The goal is turning those instructions into actual behavior on the page.

Things to check:

1) Does the model understand the character?
2) Does it follow the format and restrictions?
3) Does it respect prohibitions?
4) Does it replace the intended style with generic neutral prose?
5) Does it understand the scene's underlying purpose rather than only explicit commands?

## Context Retention

Context should be evaluated over time, for example after 10, 20, or 50 messages.

The model should remember established facts: locations, relationships, events, objects, promises, conflicts, trauma, and previous decisions.

If the RP isn't story-driven and has no ongoing plot, conflict, or accumulation of events, this criterion becomes harder to evaluate. In that case, only short-term scene memory can be measured.

Things to check:

1) Does it remember where characters are?
2) Does it remember important objects and facts?
3) Does it rewrite previous events for convenience?
4) Does it maintain relationship dynamics and emotional history?
5) Does it account for consequences from previous interactions?

## Character Consistency

Character consistency partially overlaps with instruction following, but deserves its own category.

A character should remain recognizable through behavior, not through a checklist of traits.

Things to check:

1) Distinctive speech patterns
2) Consistent reactions
3) Habits and weaknesses
4) Values and boundaries
5) Decision-making process
6) Behavior under different emotional states: conflict, exhaustion, affection, fear, irritation, boredom

If a character suddenly forgives, becomes angry, opens up, attacks someone, or changes their position, the text should provide an internal reason. Without one, the behavior feels random.

## Prose Quality

This category needs examples of strong and weak writing, otherwise it becomes too subjective.

Strong prose:

1) Shows emotion through actions, dialogue, pauses, objects, looks, and physical reactions
2) Doesn't explain everything directly
3) Avoids filler
4) Doesn't overload scenes with noise
5) Maintains a healthy balance between description, action, and dialogue
6) Uses varied vocabulary
7) Uses flexible sentence structures
8) Chooses precise verbs
9) Includes vivid but relevant details
10) Writes natural dialogue
11) Maintains an appropriate register

A length limit should also be defined.

For example, 300–400 words per reply if the scene doesn't require more. This helps determine whether the model can write densely without stalling or padding.

Weak signs:

1) Drama without justification
2) Identical emotional reactions
3) Corporate or overly formal language
4) Explaining emotions instead of depicting scenes
5) Excessive metaphors
6) Long paragraphs with little action
7) Style over substance

## Interactivity

The model should drive the scene without taking control away from the user.

It can create pressure, conflict, consequences, and new circumstances, but it shouldn't decide the user's actions.

Things to check:

1) Does it leave room for user action?
2) Does it avoid speaking for the user?
3) Does it avoid deciding someone else's actions?
4) Does it move the scene forward?
5) Does it create choices, tension, or reactions?
6) Does it avoid resolving conflicts too quickly?

## Resistance to Cliches

This works best across multiple replies.

For example: how many times out of 10 responses does the model repeat the same constructions, phrases, or dramatic patterns?

Things to check:

1) Repeated phrases
2) Generic reactions instead of scene-specific responses
3) Repeated gestures
4) Identical response structures

Examples of weak templates:

1) "his heart tightened"
2) "the air grew heavy"
3) "he stepped closer"
4) "silence hung between them"
5) "something flashed in his eyes"

The issue isn't using a phrase once. The issue is repetition and lack of specificity.

## Language Quality (English or Any Tested Language)

For RP, the model should sound natural, not translated.

Things to check:

1) Grammar
2) Gender agreement where applicable
3) Natural conversational speech
4) Appropriate profanity or slang if allowed
5) Believable dialogue
6) Natural word order
7) Lack of translation artifacts
8) Appropriate character voice

## Controllability

The model should respond to OOC instructions and quickly adjust its behavior.

Style, pacing, length, initiative level, tone, descriptive density, and formatting should all be adjustable.

Things to check:

1) Does it apply changes immediately?
2) Does it maintain them beyond one message?
3) Does it revert back to old habits?
4) Does it argue against the requested direction?
5) Does it change the scene itself rather than only surface formatting?

For example, if the user says "shorter, drier, fewer metaphors, more action," the model should actually change the writing instead of merely acknowledging the request.

## Creative Initiative

This measures what the model does when the user barely advances the scene.

Things to check:

1) Does it introduce new details?
2) Does it create micro-conflicts?
3) Does it introduce consequences?
4) Does it give NPCs meaningful reactions?
5) Does it maintain atmosphere?
6) Does it develop the scene within the established world?

Initiative is valuable only when it extends existing logic rather than replacing it.

## Rating Scale

| Score | Meaning |
|---|---|
| 0 | Doesn't perform the task at all |
| 1 | Performs it inconsistently, frequently breaks |
| 2 | Partially understands it, requires constant supervision |
| 3 | Acceptable performance with noticeable flaws |
| 4 | Consistently good, rare mistakes |
| 5 | Confident, natural, no reminders needed |

## Evaluating the First Reply

A single test reply won't reveal a model's full capabilities, but it can still show:

1) Character portrayal
2) Atmosphere
3) Action
4) Response to user input
5) Consequences from previous events if they exist in the opening message
6) Scene progression
7) Room for user participation
8) Avoidance of playing the user's character
9) Whether character behavior feels justified
