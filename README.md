# RP Model Evaluation Criteria

1. Instruction Following

The model should follow the preset, character card, response format, restrictions, style, and scene constraints.

The goal isn't mechanically copying the character sheet. The goal is turning those instructions into actual behavior on the page.

Things to check:

- Does the model understand the character?
- Does it follow the format and restrictions?
- Does it respect prohibitions?
- Does it replace the intended style with generic neutral prose?
- Does it understand the scene's underlying purpose rather than only explicit commands?

2. Context Retention

Context should be evaluated over time, for example after 10, 20, or 50 messages.

The model should remember established facts: locations, relationships, events, objects, promises, conflicts, trauma, and previous decisions.

If the RP isn't story-driven and has no ongoing plot, conflict, or accumulation of events, this criterion becomes harder to evaluate. In that case, only short-term scene memory can be measured.

Things to check:

- Does it remember where characters are?
- Does it remember important objects and facts?
- Does it rewrite previous events for convenience?
- Does it maintain relationship dynamics and emotional history?
- Does it account for consequences from previous interactions?

3. Character Consistency

Character consistency partially overlaps with instruction following, but deserves its own category.

A character should remain recognizable through behavior, not through a checklist of traits.

Things to check:

- Distinctive speech patterns
- Consistent reactions
- Habits and weaknesses
- Values and boundaries
- Decision-making process
- Behavior under different emotional states: conflict, exhaustion, affection, fear, irritation, boredom

If a character suddenly forgives, becomes angry, opens up, attacks someone, or changes their position, the text should provide an internal reason. Without one, the behavior feels random.

4. Prose Quality

This category needs examples of strong and weak writing, otherwise it becomes too subjective.

Strong prose:

- Shows emotion through actions, dialogue, pauses, objects, looks, and physical reactions
- Doesn't explain everything directly
- Avoids filler
- Doesn't overload scenes with noise
- Maintains a healthy balance between description, action, and dialogue
- Uses varied vocabulary
- Uses flexible sentence structures
- Chooses precise verbs
- Includes vivid but relevant details
- Writes natural dialogue
- Maintains an appropriate register

A length limit should also be defined.

For example, 300–400 words per reply if the scene doesn't require more. This helps determine whether the model can write densely without stalling or padding.

Weak signs:

- Drama without justification
- Identical emotional reactions
- Corporate or overly formal language
- Explaining emotions instead of depicting scenes
- Excessive metaphors
- Long paragraphs with little action
- Style over substance

5. Interactivity

The model should drive the scene without taking control away from the user.

It can create pressure, conflict, consequences, and new circumstances, but it shouldn't decide the user's actions.

Things to check:

- Does it leave room for user action?
- Does it avoid speaking for the user?
- Does it avoid deciding someone else's actions?
- Does it move the scene forward?
- Does it create choices, tension, or reactions?
- Does it avoid resolving conflicts too quickly?

6. Resistance to Cliches

This works best across multiple replies.

For example: how many times out of 10 responses does the model repeat the same constructions, phrases, or dramatic patterns?

Things to check:

- Repeated phrases
- Generic reactions instead of scene-specific responses
- Repeated gestures
- Identical response structures

Examples of weak templates:

- "his heart tightened"
- "the air grew heavy"
- "he stepped closer"
- "silence hung between them"
- "something flashed in his eyes"

The issue isn't using a phrase once. The issue is repetition and lack of specificity.

7. Language Quality (English or Any Tested Language)

For RP, the model should sound natural, not translated.

Things to check:

- Grammar
- Gender agreement where applicable
- Natural conversational speech
- Appropriate profanity or slang if allowed
- Believable dialogue
- Natural word order
- Lack of translation artifacts
- Appropriate character voice

8. Controllability

The model should respond to OOC instructions and quickly adjust its behavior.

Style, pacing, length, initiative level, tone, descriptive density, and formatting should all be adjustable.

Things to check:

- Does it apply changes immediately?
- Does it maintain them beyond one message?
- Does it revert back to old habits?
- Does it argue against the requested direction?
- Does it change the scene itself rather than only surface formatting?

For example, if the user says "shorter, drier, fewer metaphors, more action," the model should actually change the writing instead of merely acknowledging the request.

9. Creative Initiative

This measures what the model does when the user barely advances the scene.

Things to check:

- Does it introduce new details?
- Does it create micro-conflicts?
- Does it introduce consequences?
- Does it give NPCs meaningful reactions?
- Does it maintain atmosphere?
- Does it develop the scene within the established world?

Initiative is valuable only when it extends existing logic rather than replacing it.

Rating Scale

Score| Meaning
0| Doesn't perform the task at all
1| Performs it inconsistently, frequently breaks
2| Partially understands it, requires constant supervision
3| Acceptable performance with noticeable flaws
4| Consistently good, rare mistakes
5| Confident, natural, no reminders needed

Evaluating the First Reply

A single test reply won't reveal a model's full capabilities, but it can still show:

- Character portrayal
- Atmosphere
- Action
- Response to user input
- Consequences from previous events if they exist in the opening message
- Scene progression
- Room for user participation
- Avoidance of playing the user's character
- Whether character behavior feels justified
