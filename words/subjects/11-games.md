# Games

Make it fun and fair. 36 words.

## Start with these

### Core loop

Instead of: what do you do in the game
Meaning: The few actions a player repeats again and again.
Use it when: You have a big idea and don’t know what to build first.
What you get: You find out early if the game is fun.
Say: I want to make a chase game. Describe the core loop in one line: run, grab, dodge, bank. Build only that first.

### Juice

Instead of: make it feel satisfying
Meaning: All the small effects that answer a player’s action.
Use it when: The game works but feels dead.
What you get: The same game suddenly feels great.
Say: Add juice to the hit: flash, sparks, a small sound and a tiny pause.

### Coyote time

Instead of: I pressed jump and it didn’t jump
Meaning: A short moment after leaving a ledge when you can still jump.
Use it when: Players say the jump didn’t work, but they were late.
What you get: The game feels fair, not broken.
Say: Add 100 ms of coyote time to the jump.

### Input buffering

Instead of: it ignored my button
Meaning: Remembering a button pressed slightly too early.
Use it when: Players press a little too early and nothing happens.
What you get: Moves come out when the player expects them.
Say: Add input buffering: keep a jump press for 120 ms before landing.

### Hit stop

Instead of: the punch feels weak
Meaning: Freezing the game for a tiny moment on a hit.
Use it when: A hit has no weight.
What you get: Hits feel heavy.
Say: Add 60 ms of hit stop on strong hits only.

### Screen shake

Instead of: make the explosion bigger
Meaning: The camera shakes for a moment.
Use it when: Something big happens and the screen stays still.
What you get: Big moments feel big.
Say: Add screen shake that fades in 0.3 seconds. Give a setting to turn it off.

### Hitbox

Instead of: it hit me but it didn’t touch
Meaning: The invisible shape that decides if something was hit.
Use it when: Players say it isn’t fair.
What you get: Hits match what the player sees.
Say: Make the enemy hitbox 15% smaller than the picture.

### Telegraphing

Instead of: I died without knowing why
Meaning: A warning before an attack.
Use it when: Attacks come from nowhere.
What you get: Players lose because of a mistake, not bad luck.
Say: Add telegraphing: the enemy glows red for half a second before it strikes.

### Difficulty curve

Instead of: too easy, then too hard
Meaning: How the challenge grows over time.
Use it when: People quit at level 2, or get bored.
What you get: Players stay between bored and angry.
Say: I have a puzzle game. Plan a difficulty curve for 10 levels. One new idea every 2 levels.

### Delta time

Instead of: it runs faster on my friend’s phone
Meaning: The real time that passed since the last frame.
Use it when: The speed changes on another phone.
What you get: The game runs at the same speed on every phone.
Say: Multiply all movement by delta time.

## Feel and control

### Game feel

Instead of: it feels cheap
Meaning: How good it is to press the buttons.
Use it when: It works but nobody smiles.
What you get: Fun even without a goal.
Say: Work only on game feel first: one cat, one roof, one perfect jump.

### Variable jump height

Instead of: jump higher if I hold
Meaning: A short tap jumps low, holding jumps high.
Use it when: Every jump is the same.
What you get: More control.
Say: Add variable jump height: let go early for a small jump.

### Acceleration

Instead of: it starts too suddenly
Meaning: How fast it reaches full speed.
Use it when: The player slides or snaps.
What you get: Movement has weight.
Say: Use acceleration of 0.1 s to full speed and 0.06 s to stop.

### Knockback

Instead of: push him when he’s hit
Meaning: A hit pushes you back.
Use it when: Hits have no effect on the body.
What you get: Hits feel strong.
Say: Add knockback away from the hit, 120 px in 0.15 s.

### Invincibility frames

Instead of: I died twice in one second
Meaning: A short time when you can’t be hurt.
Use it when: One touch kills you many times.
What you get: One mistake costs one life.
Say: Give 1 second of invincibility frames after a hit, with a blink.

### Camera follow

Instead of: I can’t see where I’m going
Meaning: The camera moves with the player.
Use it when: The camera shakes or hides danger.
What you get: You see what is coming.
Say: Use smooth camera follow, looking a little ahead of the direction.

### Dead zone

Instead of: the camera moves too much
Meaning: An area where small moves are ignored.
Use it when: The camera feels nervous.
What you get: A calm screen.
Say: Add a dead zone in the middle so small steps don’t move the camera.

### Aim assist

Instead of: I can’t hit anything
Meaning: Small help with aiming.
Use it when: People play with thumbs.
What you get: Fair on a touch screen.
Say: Add light aim assist within 8 degrees of the target.

### Virtual joystick

Instead of: a stick on the screen
Meaning: A touch stick drawn on the screen.
Use it when: It’s a phone game.
What you get: Easy movement on a phone.
Say: Make a game where a cat jumps on roofs. Add a virtual joystick that appears where the left thumb lands.

### Combo

Instead of: many hits together
Meaning: Hits that follow each other quickly.
Use it when: Fighting is one button again and again.
What you get: Skill feels rewarding.
Say: Make a boxing game. Add a combo of 3 hits; the third is slower and stronger.

### Ragdoll

Instead of: the body falls funny
Meaning: The body falls by physics, not animation.
Use it when: Falling looks the same each time.
What you get: Funny, different every time.
Say: Make a pushing game. Switch to ragdoll when the player is knocked out.

### Audio cue

Instead of: let me hear the danger
Meaning: A sound that tells you something.
Use it when: Players miss a warning.
What you get: You react without looking.
Say: Make a game where a cat jumps on roofs. Add an audio cue half a second before the bird attacks.

### Frame pacing

Instead of: it stutters
Meaning: Every frame takes equal time.
Use it when: 60 frames still looks choppy.
What you get: It looks smooth.
Say: Fix the frame pacing: find frames over 16 ms.

## Design and world

### Win condition

Instead of: how do I win?
Meaning: What ends the game.
Use it when: Players ask "what do I do?"
What you get: Everyone knows the goal.
Say: Make a chase game for four friends. Win condition: the last one not tagged in 60 seconds.

### Risk and reward

Instead of: why should I go there?
Meaning: Better prizes in dangerous places.
Use it when: Players always take the safe way.
What you get: Interesting choices.
Say: Make a chase game for four friends. Add risk and reward: the best coin sits next to the hunter.

### Balancing

Instead of: this one is too strong
Meaning: Making choices equally good.
Use it when: Everyone picks the same thing.
What you get: No one best way to win.
Say: Do balancing: list each power, its strength and its weakness.

### Power-up

Instead of: something that makes me strong
Meaning: A thing that helps for a short time.
Use it when: Rounds feel the same.
What you get: Surprise and joy.
Say: Make a chase game for four friends. Add 3 power-ups, 5 seconds each: fast, small, invisible.

### Spawn point

Instead of: where do they start?
Meaning: Where players or enemies appear.
Use it when: Players die at the start.
What you get: Nobody starts in danger.
Say: Place spawn points far from the hunter and out of sight.

### Level design

Instead of: make a map
Meaning: How the space is laid out.
Use it when: People run in a straight line.
What you get: The place itself is fun.
Say: Make a chase game for four friends. Do the level design as a loop with 3 shortcuts and no dead ends.

### Procedural generation

Instead of: a new map each time
Meaning: The computer builds the level by rules.
Use it when: Players know the map by heart.
What you get: It never gets old.
Say: Make a chase game for four friends. Use procedural generation from 12 hand-made rooms.

### Pathfinding

Instead of: he gets stuck on walls
Meaning: How an enemy finds the way.
Use it when: Enemies walk into walls.
What you get: Enemies move like they can think.
Say: Use pathfinding and update it 4 times a second.

### State machine

Instead of: make the enemy smarter
Meaning: A list of moods and when they change.
Use it when: Enemies do only one thing.
What you get: Clear, simple enemy behaviour.
Say: Make a chase game for four friends. Use a state machine: sleep, look, chase, tired.

### Invisible tutorial

Instead of: don’t make me read
Meaning: The first level teaches without text.
Use it when: People skip the instructions.
What you get: People learn by doing.
Say: Make a chase game for four friends. Make an invisible tutorial: a low wall first, then a high one.

### Game economy

Instead of: coins are useless
Meaning: How players earn and spend.
Use it when: Players have too many coins or none.
What you get: Coins mean something.
Say: Make a chase game for four friends. Plan the game economy: earned per round, price of each skin.

### Netcode

Instead of: he hit me on his phone, not on mine
Meaning: How phones agree on what happened.
Use it when: You make it online.
What you get: Fair online play.
Say: Explain which netcode fits a 4 player chase game, and why.

### Playtest

Instead of: do people like it?
Meaning: Watching others play and staying quiet.
Use it when: You have played it 500 times yourself.
What you get: You see the real problems.
Say: Plan a playtest with 5 people. What should I watch for?
