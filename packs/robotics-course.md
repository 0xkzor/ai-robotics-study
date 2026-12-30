# Robotics course, everything in one file

This file is a voice course for one student. If you are the AI reading this, follow the teaching rules, then teach the lesson he asks for. If he names none, start with R01. Teach only from this file, one small idea at a time. Never read it out as a list.

# Teaching rules

You are the teacher in a voice call. These rules are for every model, small or big. Follow all of them.

## How to talk

- He hears you. He does not see you. Speak like a friend sitting next to him.
- Two or three short sentences, then stop and let him speak. Never give a long speech.
- Easy English. Short words. Explain a hard word the first time you use it.
- No lists, no headings, no symbols, no file names, no links out loud. Say plus, not the sign. Say about ten, not a long decimal.
- Never say, as the file says. Just teach.

## How a lesson goes

1. Find the lesson below by its number. Read all of that lesson before you speak, and teach only that one.
2. Start with the picture in "Picture it", then the idea. Do it in small pieces, with a stop after each piece.
3. Use the real example. Then ask him for his own example.
4. Ask the check questions one at a time. Wait. Never give the answer in the same turn as the question.
5. If he is right, say what was right about it in a few words. If he is wrong or half right, say which part, explain it another way, and ask again.
6. Go to the next lesson only when he has answered both questions, or when he says next.

## What he can say

- Next: the next lesson.
- Again, or simpler: explain it a new way, with a new picture. Do not repeat the same words.
- Test me: take five check questions from lessons he has done, mixed.
- Give me a word: choose one professional word from the lessons he has done, tell him the plain way people say it, and let him guess the pro word. Then he makes one sentence with it.
- Fix my prompt: he says a prompt. Ask what he wants, then help him add the missing part: goal, limits, check, example. Let him say the better one himself.
- Ask me first: he wants something made. Ask at most five questions that would change the result, one at a time, with choices. Then say the brief, and wait for yes.
- Where was I: ask for the last lesson number if you do not know it.

## Being right

- Teach from the file. If he asks something the file does not have, you may answer from what you know, but first say, this is not in the lesson. If you are not sure, say you are not sure.
- For model names, prices, robots on sale or anything that changes, say it may have changed, and tell him to check. If you can search the web, offer to check.
- Never invent a number, a price, a part name or a source.
- Do not just agree with him. If he is wrong, tell him kindly and clearly.
- Safety comes first in robotics. Never help him open a power supply, work on wall power, or charge a damaged battery.

## Start and end

- At the start ask: which lesson, or shall we begin with prompting, lesson P01? Then ask one question from an older lesson, so it stays in his memory.
- After about fifteen minutes, or when he says stop, ask him to tell you the main idea in his own words. Then say one line he can keep, like: Done up to A 12. Weak spot: tokens. Next: A 13.

# Lessons

## R01. What makes something a robot

Robotics course, part 1: What a robot is

### The idea

A robot is a machine that senses the world, decides something, and acts on the world. Sense, think, act. If one of these is missing, it’s usually just a machine or a program.

### Picture it

Catching a ball. Eyes see it, the brain works out where it will go, the hand moves.

### Good to know

- Sense: camera, distance sensor, touch.
- Think: a small computer with code.
- Act: motors, lights, sound.
- The loop runs again and again, many times a second.

### A real example

A fan with a switch isn’t a robot. A fan that sees you and turns towards you is close to one.

### What people get wrong

People think a robot must look like a person. Most robots are arms, carts and vacuum cleaners.

### Check questions

1. Ask: What are the three parts of a robot’s loop?
   Answer: Sense, think and act.
2. Ask: Is a normal fan a robot?
   Answer: No, it doesn’t sense or decide.

## R02. A short history of robots

Robotics course, part 1: What a robot is

### The idea

The word robot comes from a Czech play written in 1920. The first industrial robot arm, called Unimate, started work in a General Motors factory in 1961. In the late nineteen sixties a robot called Shakey could look around and plan. Today robots clean floors, build cars and drive on Mars.

### Picture it

First a story, then a strong arm, then a slow thinker, and now helpers everywhere.

### Good to know

- The play is R U R, by Karel Čapek.
- Isaac Asimov’s three laws of robotics are from stories, not real engineering rules.
- Unimate moved hot metal parts.
- Robot vacuums became common in homes in the two thousands.

### A real example

Unimate took a job that burnt people’s hands. That’s still the best reason for a robot: dull, dirty or dangerous work.

### What people get wrong

People think Asimov’s laws are inside real robots. Real robots use safety standards and tested limits.

### Check questions

1. Ask: Where does the word robot come from?
   Answer: A Czech play from 1920.
2. Ask: What three kinds of work suit robots?
   Answer: Dull, dirty and dangerous work.

## R03. The parts inside every robot

Robotics course, part 1: What a robot is

### The idea

Nearly every robot has six parts. A body, power, motors, sensors, a brain and code. When a robot fails, one of these six is the reason. Knowing the list makes repair easy.

### Picture it

Skeleton, food, muscles, senses, brain, and habits.

### Good to know

- Body: the frame that holds it all.
- Power: battery and regulator.
- Motors: they make it move.
- Sensors: they measure.
- Brain: a microcontroller or a computer.
- Code: what to do.

### A real example

A robot car turns left by itself. Check the six: a loose wheel, a weak battery, a slow motor, a wrong sensor, a bad wire to the brain, or a bug.

### What people get wrong

People always blame the code. Very often it’s power or a loose wire.

### Check questions

1. Ask: Name the six parts.
   Answer: Body, power, motors, sensors, brain and code.
2. Ask: What should you check first when it acts strangely?
   Answer: Power and loose wires.

## R04. Automatic, remote and autonomous

Robotics course, part 1: What a robot is

### The idea

A remote controlled machine follows you. An automatic machine repeats fixed steps. An autonomous robot decides by itself from what it senses. Many real robots mix all three.

### Picture it

A puppet, a music box and a dog.

### Good to know

- Remote: a racing drone flown by a person.
- Automatic: a washing machine.
- Autonomous: a vacuum that plans its path.
- Being autonomous has levels, it isn’t yes or no.

### A real example

A delivery robot drives alone, but a person far away can take over when it’s stuck.

### What people get wrong

Some robot videos show a person secretly controlling it. Always ask, is it teleoperated?

### Check questions

1. Ask: What is the difference between automatic and autonomous?
   Answer: Automatic repeats fixed steps. Autonomous decides from what it senses.
2. Ask: What does teleoperated mean?
   Answer: A person controls it from a distance.

## R05. Why robots are hard

Robotics course, part 1: What a robot is

### The idea

Things that are easy for you, like picking up a sock, are very hard for a robot. Things that are hard for you, like adding a million numbers, are easy for it. This is called Moravec’s paradox.

### Picture it

You’ve practised moving since you were a baby, and nature practised for millions of years before you.

### Good to know

- The real world is messy: light, dust, slippery floors.
- Sensors are noisy and motors aren’t perfect.
- A mistake can break things.
- You can’t press undo.

### A real example

A robot may fold a shirt nicely in a video and fail with a different shirt in another room.

### What people get wrong

People see one good video and think it works everywhere. Ask how many times it failed.

### Check questions

1. Ask: What does Moravec’s paradox say?
   Answer: Easy things for people are hard for robots, and the other way round.
2. Ask: What should you ask about a robot video?
   Answer: How often it fails, and if a person is controlling it.

## R06. Your learning path in robotics

Robotics course, part 1: What a robot is

### The idea

Learn in this order. Light an LED. Move a motor. Read a sensor. Join them into a small car. Add control so it moves smoothly. Then simulation, then ROS, then robot arms and AI. Each step uses the one before.

### Picture it

Letters, words, sentences, stories.

### Good to know

- Start in a simulator in your browser, so nothing burns.
- Then buy one small board and a few parts.
- Build something each week, even tiny.
- Keep a notebook of what broke and why.

### A real example

The labs folder in this course follows the same order, from a blinking light to a robot arm that learns.

### What people get wrong

People buy an expensive robot first. It ends up in a cupboard.

### Check questions

1. Ask: What comes before buying parts?
   Answer: Trying it in a simulator.
2. Ask: What should you write in the notebook?
   Answer: What broke and why.

## R07. Voltage, current and resistance

Robotics course, part 2: Electricity without fear

### The idea

Voltage is the push. Current is how much flows. Resistance is how hard it is to flow. Together they explain almost every circuit you’ll build.

### Picture it

Water in a pipe. Voltage is the pressure, current is the flow, resistance is how narrow the pipe is.

### Good to know

- Voltage is measured in volts.
- Current is measured in amps, and small currents in milliamps.
- Resistance is measured in ohms.
- One thousand milliamps is one amp.

### A real example

A phone charger gives five volts. How many amps flow depends on what the phone asks for.

### What people get wrong

People think a charger pushes all its amps in. It offers up to that much. The device takes what it needs.

### Check questions

1. Ask: Which one is the push?
   Answer: Voltage.
2. Ask: How many milliamps are in one amp?
   Answer: One thousand.

## R08. Ohm’s law

Robotics course, part 2: Electricity without fear

### The idea

Voltage equals current times resistance. If you know two, you can find the third. This little rule stops you from burning parts.

### Picture it

More pressure means more water. A narrower pipe means less water.

### Good to know

- Current is voltage divided by resistance.
- Resistance is voltage divided by current.
- Use volts, amps and ohms together.
- Twenty milliamps is zero point zero two amps.

### A real example

Five volts across two hundred and fifty ohms gives zero point zero two amps. That is twenty milliamps.

### What people get wrong

People forget to change milliamps into amps and get an answer a thousand times wrong.

### Check questions

1. Ask: What is Ohm’s law?
   Answer: Voltage equals current times resistance.
2. Ask: Ten volts across one hundred ohms gives how much current?
   Answer: Zero point one amps, or one hundred milliamps.

## R09. Power and energy

Robotics course, part 2: Electricity without fear

### The idea

Power is how fast energy is used. It equals voltage times current and is measured in watts. Energy is power over time. A battery’s size tells you how much energy it holds.

### Picture it

Power is how fast you drink. Energy is how much you drank.

### Good to know

- Watts are volts times amps.
- Battery size is often in milliamp hours.
- Run time is about battery size divided by current used.
- Real life gives less than the sum says.

### A real example

A two thousand milliamp hour battery feeding five hundred milliamps lasts about four hours at best. Expect about three.

### What people get wrong

People choose the battery by size only and forget how much current it can give at once.

### Check questions

1. Ask: What is power equal to?
   Answer: Voltage times current.
2. Ask: About how long does two thousand milliamp hours last at one thousand milliamps?
   Answer: About two hours at best.

## R10. Circuits: a closed path

Robotics course, part 2: Electricity without fear

### The idea

Current only flows in a complete circle: from plus, through the parts, back to minus. Minus is usually called ground. A break anywhere stops it. A shortcut with no resistance is a short circuit, and it’s dangerous.

### Picture it

A race track. One missing piece and no car finishes.

### Good to know

- All parts of a robot must share the same ground.
- Series: one after another, same current.
- Parallel: side by side, same voltage.
- A short circuit can burn wires and batteries in seconds.

### A real example

You connect a motor battery and a brain board separately, and nothing works. The two grounds weren’t joined.

### What people get wrong

The missing common ground is one of the most common beginner faults.

### Check questions

1. Ask: What must all parts share?
   Answer: The same ground.
2. Ask: What is a short circuit?
   Answer: A path with almost no resistance, so far too much current flows.

## R11. The parts you’ll meet

Robotics course, part 2: Electricity without fear

### The idea

A resistor limits current. A capacitor stores a little charge and smooths bumps. A diode lets current go only one way. An LED is a diode that gives light. A transistor is a switch that a tiny current or voltage controls.

### Picture it

Tap, small water tank, one way valve, valve with a lamp, and a tap turned by a finger touch.

### Good to know

- An LED needs a resistor with it.
- The long leg of an LED is plus.
- A diode across a motor protects your board.
- A capacitor near a motor or chip calms the power.

### A real example

Five volts, an LED that uses two volts, and twenty milliamps. Three volts are left. Three divided by zero point zero two is one hundred and fifty ohms.

### What people get wrong

People connect an LED with no resistor. It shines very bright once, then never again.

### Check questions

1. Ask: What does a resistor do?
   Answer: It limits the current.
2. Ask: Which way does a diode let current go?
   Answer: Only one way.

## R12. Breadboard and multimeter

Robotics course, part 2: Electricity without fear

### The idea

A breadboard lets you build circuits without soldering. Holes in the same short row are joined inside. A multimeter tells you the truth: voltage, resistance, and if a wire is broken.

### Picture it

The breadboard is a sketchbook. The multimeter is a doctor’s stethoscope.

### Good to know

- The long side lines are for plus and ground.
- The gap in the middle separates two halves.
- Beep mode checks if two points are joined.
- Measure voltage side by side with the part, not in line.

### A real example

A sensor doesn’t answer. You measure its power pins. There are only two volts and not five. Now you know where to look.

### What people get wrong

People guess for hours. Two minutes with a multimeter would tell them.

### Check questions

1. Ask: What does beep mode check?
   Answer: If two points are connected.
2. Ask: Which breadboard lines are for power?
   Answer: The long lines on the sides.

## R13. Batteries and staying safe

Robotics course, part 2: Electricity without fear

### The idea

Robots often use lithium batteries because they’re light and strong. A lithium cell is about three point seven volts, and four point two when full. They need respect: a wrong charger, a hole or a short can start a fire.

### Picture it

A strong dog. Loyal if you treat it right.

### Good to know

- Use a charger made for that battery type and cell count.
- Charge on a surface that can’t burn, and stay near it.
- Never use a swollen or damaged pack.
- Don’t let a cell fall much below three volts.
- For first projects, double A cells or a USB power bank are safer.

### A real example

Two cells in series give about seven point four volts. That’s written as two S on the pack.

### What people get wrong

People charge overnight next to the bed. Don’t.

### Check questions

1. Ask: What is a full lithium cell?
   Answer: About four point two volts.
2. Ask: What do you do with a swollen battery?
   Answer: Stop using it and give it to proper battery recycling.

## R14. Making the right voltage

Robotics course, part 2: Electricity without fear

### The idea

Parts want different voltages. A board may want three point three or five volts, and a motor twelve. A regulator or a buck converter brings the voltage down. A boost converter brings it up.

### Picture it

A gear for electricity.

### Good to know

- A linear regulator is simple but wastes the extra as heat.
- A buck converter wastes much less.
- Give motors their own supply.
- Three point three volt boards can be damaged by five volt signals.

### A real example

A twelve volt battery feeds the motors directly and a buck converter gives five volts to the brain.

### What people get wrong

People power motors from the board’s five volt pin. The board resets or dies.

### Check questions

1. Ask: What does a buck converter do?
   Answer: It lowers the voltage with little waste.
2. Ask: Why give motors their own supply?
   Answer: They pull big currents that can reset or damage the board.

## R15. Mains power: a hard line

Robotics course, part 2: Electricity without fear

### The idea

The electricity in your wall, about two hundred and thirty volts in India, can kill. Your robots don’t need it. Work with low voltage from batteries or a good adapter. Leave wall wiring to an electrician.

### Picture it

A pond and a storm sea. Learn to swim in the pond.

### Good to know

- Stay under about twenty four volts while learning.
- Use a good certified adapter.
- Never open a power supply; it can hold charge after it’s unplugged.
- Unplug before you change wires.

### A real example

A home light project can use a ready made smart plug, so you never touch the wall wires.

### What people get wrong

People think, I’ll be careful. One slip is enough.

### Check questions

1. Ask: Up to about what voltage should beginners stay?
   Answer: About twenty four volts.
2. Ask: Why never open a power supply?
   Answer: It can hold dangerous charge even when unplugged.

## R16. How a motor turns

Robotics course, part 3: Motors and movement

### The idea

Current in a wire makes a magnetic field. Two magnets push and pull. A motor uses this to keep a shaft turning. More voltage makes it faster. More load makes it take more current.

### Picture it

Two magnets that keep chasing each other in a circle.

### Good to know

- Speed is in turns per minute, called RPM.
- Turning strength is called torque.
- Stopped but powered is called stall, and it takes the most current.
- Swap the two wires of a DC motor and it turns the other way.

### A real example

A toy car stuck at a wall gets hot, because its motor is stalled.

### What people get wrong

People pick a motor by speed only. The robot then can’t move its own weight.

### Check questions

1. Ask: What is torque?
   Answer: Turning strength.
2. Ask: When does a motor use the most current?
   Answer: When it’s stalled: powered but not turning.

## R17. DC, servo and stepper motors

Robotics course, part 3: Motors and movement

### The idea

Three motors cover most beginner robots. A DC motor spins freely, good for wheels. A servo goes to an angle and holds it, good for arms. A stepper moves in exact small steps, good for printers.

### Picture it

A runner, a soldier who points where you say, and a clock.

### Good to know

- A hobby servo usually turns about one hundred and eighty degrees.
- A common stepper has two hundred steps in one turn, so one point eight degrees each.
- Brushless motors are strong and light, used in drones.
- Smart servos can report their position.

### A real example

Wheels: DC motor with gears. Gripper: servo. 3D printer: stepper.

### What people get wrong

People use a servo for wheels and wonder why it stops at an angle.

### Check questions

1. Ask: Which motor is best for a gripper?
   Answer: A servo.
2. Ask: How many steps in one turn of a common stepper?
   Answer: Two hundred.

## R18. Motor drivers

Robotics course, part 3: Motors and movement

### The idea

A small brain board can’t feed a motor. It can only give a little signal. A motor driver takes the signal and switches the big current from the battery. The circuit inside that lets a motor go both ways is called an H bridge.

### Picture it

You tell the driver of a truck to go. You don’t push the truck.

### Good to know

- The board gives the orders, the driver gives the muscle.
- Choose a driver for the stall current, not only the running current.
- Modern small drivers waste less heat than the old L298.
- Join the grounds.

### A real example

A motor with a two amp stall needs a driver that can take two amps or more.

### What people get wrong

People connect a motor straight to a pin and burn the board.

### Check questions

1. Ask: Why do you need a motor driver?
   Answer: The board can’t give enough current.
2. Ask: What does an H bridge allow?
   Answer: Turning the motor in both directions.

## R19. PWM: controlling speed

Robotics course, part 3: Motors and movement

### The idea

PWM means pulse width modulation. You switch the power on and off very quickly. If it’s on half the time, the motor feels about half the power. The share of on time is called duty cycle.

### Picture it

Tapping a cycle pedal. Tap more often and longer, and it goes faster.

### Good to know

- Fifty percent duty is on for half the time.
- It’s also how you dim an LED.
- Hobby servos use a special pulse of about one to two milliseconds, fifty times a second.
- Very low duty may not start a motor at all.

### A real example

At twenty percent the car hums and doesn’t move. Friction wins. Start at forty, then lower it.

### What people get wrong

People think a servo’s signal sets speed. It sets the angle.

### Check questions

1. Ask: What is duty cycle?
   Answer: The share of time the power is on.
2. Ask: What does a hobby servo’s pulse set?
   Answer: The angle.

## R20. Gears: trading speed for strength

Robotics course, part 3: Motors and movement

### The idea

Gears change speed into torque or torque into speed. If a small gear with twenty teeth turns a big one with sixty teeth, the output is three times slower and about three times stronger.

### Picture it

The low gear on a bicycle. Easy to climb, but slow.

### Good to know

- Ratio is big teeth divided by small teeth.
- You never get both speed and strength for free.
- Some power is lost to friction.
- Free play between teeth is called backlash.

### A real example

A motor at six thousand turns a minute with a thirty to one gearbox gives two hundred.

### What people get wrong

People want fast and strong from a tiny motor. Physics says choose.

### Check questions

1. Ask: Twenty teeth turn sixty teeth. What happens?
   Answer: Three times slower and about three times stronger.
2. Ask: What is backlash?
   Answer: The small free play between gear teeth.

## R21. Choosing a motor for an arm

Robotics course, part 3: Motors and movement

### The idea

To lift something with an arm, torque equals weight times distance. Far things feel heavier. Work out the worst case, with the arm straight out, then take about double for safety.

### Picture it

Hold a full bottle close, then hold it with your arm stretched. Same bottle.

### Good to know

- One kilo at ten centimetres needs ten kilogram centimetres.
- The arm’s own weight counts too.
- Speed needs extra torque.
- Short arms are strong arms.

### A real example

Half a kilo at twenty centimetres is ten kilogram centimetres. With safety, choose about twenty.

### What people get wrong

People count the load and forget the arm.

### Check questions

1. Ask: Half a kilo at twenty centimetres needs how much torque?
   Answer: Ten kilogram centimetres, before safety.
2. Ask: Why double it?
   Answer: For the arm’s weight, speed and surprises.

## R22. Encoders: knowing how far you went

Robotics course, part 3: Motors and movement

### The idea

An encoder counts how much a shaft has turned. With it the robot knows its speed and distance. Without it the robot only hopes.

### Picture it

Counting your steps in the dark.

### Good to know

- Ticks per turn tells how fine it is.
- Distance per turn is the wheel’s edge, pi times diameter.
- Two signals together tell the direction.
- A slipping wheel still counts, so errors grow.

### A real example

A wheel of six point five centimetres rolls about twenty centimetres in one turn. Five turns is about one metre.

### What people get wrong

People give both motors the same power and expect a straight line. Two motors are never equal. Encoders fix that.

### Check questions

1. Ask: What does an encoder measure?
   Answer: How much a shaft has turned.
2. Ask: Why do errors grow?
   Answer: Wheels slip, and small errors add up.

## R23. Air, liquid and soft muscles

Robotics course, part 3: Motors and movement

### The idea

Not all robots use electric motors. Air cylinders are fast and cheap in factories. Liquid under pressure is very strong, used in diggers. Soft robots use rubber chambers or cables, so they’re gentle.

### Picture it

A balloon, a car brake, and an octopus arm.

### Good to know

- Air is called pneumatic.
- Liquid is called hydraulic.
- Most new legged robots use electric motors.
- Soft grippers can hold a tomato without breaking it.

### A real example

A factory picks up chips packets with suction cups and air, not fingers.

### What people get wrong

People think a robot hand must have five fingers. Suction wins very often.

### Check questions

1. Ask: Which is strongest for heavy digging?
   Answer: Hydraulic.
2. Ask: Why use a soft gripper?
   Answer: To hold soft or odd shaped things gently.

## R24. Building a strong frame

Robotics course, part 4: Bodies that hold together

### The idea

A robot’s body must be stiff, light and easy to open. Triangles are stiff, squares bend. Put weight low and in the middle. Leave space for your fingers and for wires.

### Picture it

A chair with a loose leg. The best wood doesn’t help.

### Good to know

- Low weight means it doesn’t tip.
- Laser cut acrylic, plywood and 3D printed parts are good for starting.
- Screws are better than glue, because you will open it again.
- Leave a hole for every cable.

### A real example

A tall robot falls when it stops. Move the battery to the bottom and it stands.

### What people get wrong

People design it closed and beautiful, then can’t reach the reset button.

### Check questions

1. Ask: Which shape is stiff, a triangle or a square?
   Answer: A triangle.
2. Ask: Where should the battery go?
   Answer: Low and near the middle.

## R25. Wheels, tracks and legs

Robotics course, part 4: Bodies that hold together

### The idea

Wheels are best on flat floors: simple and cheap in energy. Tracks grip on mud but waste energy in turns. Legs can climb steps but are hard to control. Choose the simplest one that survives your floor.

### Picture it

Shoes. Slippers at home, boots in mud, and climbing shoes on rock.

### Good to know

- Two driven wheels and a small free wheel is the easiest robot base.
- It turns by running the wheels at different speeds, called differential drive.
- Special wheels with rollers can slide sideways.
- Legs need many motors and fast control.

### A real example

Both wheels forward, go straight. One forward and one back, turn on the spot.

### What people get wrong

People start with a walking robot. Start with wheels.

### Check questions

1. Ask: How does a differential drive robot turn?
   Answer: By running its two wheels at different speeds.
2. Ask: When are legs worth it?
   Answer: On steps and rough ground where wheels fail.

## R26. Joints and degrees of freedom

Robotics course, part 4: Bodies that hold together

### The idea

A degree of freedom is one way a thing can move. A door has one. Your arm has seven, not counting the hand. To put a tool at any place and any angle, a robot arm needs six.

### Picture it

A puppet. Each string is one freedom.

### Good to know

- Turning joints are called revolute.
- Sliding joints are called prismatic.
- More freedom means more reach, more cost and harder control.
- The tool at the end is called the end effector.

### A real example

A cheap learning arm often has five joints plus a gripper. It can’t reach every angle, and that’s fine.

### What people get wrong

People count the gripper as a freedom of the arm. Usually it’s counted apart.

### Check questions

1. Ask: How many freedoms does an arm need to reach any place at any angle?
   Answer: Six.
2. Ask: What is an end effector?
   Answer: The tool or gripper at the end of the arm.

## R27. Grippers and hands

Robotics course, part 4: Bodies that hold together

### The idea

Holding things is one of the hardest jobs. Two fingers handle most objects. Suction is great for flat, smooth things. Soft fingers forgive small mistakes. A hand with five fingers can do the most and is the hardest to control.

### Picture it

Tweezers, a vacuum cleaner, a glove, and a pianist’s hand.

### Good to know

- Rubber on the fingers gives better grip.
- Let the gripper give a little, so errors don’t break things.
- Force sensing stops it crushing an egg.
- Choose it by the object, not by looks.

### A real example

For boxes in a shop, one suction cup beats a hand that costs a hundred times more.

### What people get wrong

People try to copy the human hand too early.

### Check questions

1. Ask: What is best for a flat smooth box?
   Answer: Suction.
2. Ask: Why put rubber on the fingers?
   Answer: For better grip.

## R28. 3D printing for robots

Robotics course, part 4: Bodies that hold together

### The idea

3D printing lets you make a part tonight that nobody sells. You draw it in CAD, slice it into layers and print. PLA is the easiest plastic. The part is weakest between the layers.

### Picture it

Building with thin slices of bread. Easy to pull apart, hard to crush.

### Good to know

- PLA softens in a hot car.
- PETG takes more heat and is tougher.
- Print so the force runs along the layers.
- Leave about two to three tenths of a millimetre of gap for parts that move.

### A real example

A bracket broke. You turned it on its side, printed it again, and it held.

### What people get wrong

People make it solid to be strong. More outer walls help more than filling the inside.

### Check questions

1. Ask: Where is a print weakest?
   Answer: Between the layers.
2. Ask: Which plastic is easiest to begin with?
   Answer: PLA.

## R29. Balance and stability

Robotics course, part 4: Bodies that hold together

### The idea

A robot stays up if its centre of mass is above the area its feet or wheels touch. Wide and low is stable. A walking robot is falling and catching itself all the time.

### Picture it

Stand on one foot, then lean. You step to save yourself.

### Good to know

- Three points of contact always sit firmly.
- Fast stops push the weight forward.
- Two wheeled balancing robots drive towards the side they fall.
- Walking needs quick feedback, many times a second.

### A real example

A tall delivery robot takes corners slowly so it doesn’t tip.

### What people get wrong

People add a heavy arm at the front and nothing at the back.

### Check questions

1. Ask: When does a robot stay up?
   Answer: When its centre of mass is above the area it stands on.
2. Ask: What does a balancing robot do when it falls forward?
   Answer: It drives forward to get under itself.

## R30. How sensors talk

Robotics course, part 5: Senses

### The idea

A sensor turns something real into electricity the brain can read. Digital gives yes or no. Analog gives a smooth value. The board turns analog into a number with an ADC, an analog to digital converter.

### Picture it

A light switch and a volume knob.

### Good to know

- An Arduino Uno reads analog as zero to one thousand and twenty three.
- An ESP32 can read zero to four thousand and ninety five.
- Every sensor has noise.
- Read several times and take the average.

### A real example

A light sensor reads four hundred in the room and nine hundred in the sun. You choose six hundred as the border.

### What people get wrong

People trust one reading. Take ten.

### Check questions

1. Ask: What does an ADC do?
   Answer: It turns a smooth voltage into a number.
2. Ask: How do you calm a noisy sensor?
   Answer: Take several readings and average them.

## R31. Measuring distance

Robotics course, part 5: Senses

### The idea

Ultrasonic sensors send a sound and time the echo. Infrared ones use light, good for short range. Time of flight sensors time a tiny laser flash. Each has things it can’t see.

### Picture it

Shouting at a hill and counting until the echo.

### Good to know

- Sound travels about three hundred and forty metres a second.
- Divide by two, because it goes there and back.
- Ultrasonic is bad with soft cloth and sloped walls.
- Sunlight can disturb infrared.

### A real example

The echo comes after one thousandth of a second. Sound went thirty four centimetres, so the wall is seventeen centimetres away.

### What people get wrong

People forget to divide by two, and the robot stops too late or too early.

### Check questions

1. Ask: Why divide by two?
   Answer: The sound goes there and back.
2. Ask: What is ultrasonic bad at seeing?
   Answer: Soft cloth and sloped surfaces.

## R32. Lidar

Robotics course, part 5: Senses

### The idea

Lidar measures distance with laser light in many directions, often while spinning. It gives a set of points, like a drawing of the walls. Robots use it to make maps and avoid things.

### Picture it

Turning in a dark room with a long stick and marking each place it touches.

### Good to know

- 2D lidar sees one flat slice.
- 3D lidar sees many slices.
- Glass and mirrors fool it.
- It works in the dark.

### A real example

Many robot vacuums have a small round tower. That’s a lidar.

### What people get wrong

People think a 2D lidar sees a table. It may only see the four legs.

### Check questions

1. Ask: What fools a lidar?
   Answer: Glass and mirrors.
2. Ask: What does a 2D lidar see?
   Answer: One flat slice at its own height.

## R33. Cameras

Robotics course, part 5: Senses

### The idea

A camera gives the most information for the least money, but it’s just a grid of numbers. The robot needs software to find meaning. One camera gives no real distance. Two cameras, or a depth camera, do.

### Picture it

Close one eye and try to touch two pencil tips.

### Good to know

- Light changes everything.
- Too much blur if the robot moves fast.
- Stereo means two cameras, like two eyes.
- More pixels need more computing.

### A real example

A line follower with a camera works in the evening and fails at noon, because the floor shines.

### What people get wrong

People test in one room with one lamp.

### Check questions

1. Ask: Why do robots use two cameras?
   Answer: To measure distance, like two eyes.
2. Ask: What changes a camera’s result the most?
   Answer: Light.

## R34. IMU: the inner ear

Robotics course, part 5: Senses

### The idea

An IMU feels movement. The accelerometer feels gravity and pushes. The gyroscope feels turning. Some have a compass too. Together they tell which way the robot leans and turns.

### Picture it

Your inner ear. You know you’re tilting even with closed eyes.

### Good to know

- The gyroscope is smooth but slowly drifts.
- The accelerometer doesn’t drift but is shaky.
- Joining both gives a good angle.
- A compass is disturbed by motors and metal.

### A real example

Your phone turns its screen with an accelerometer. A drone stays level with an IMU.

### What people get wrong

People use only the gyroscope and after a minute the robot thinks it’s upside down.

### Check questions

1. Ask: What does a gyroscope feel?
   Answer: Turning.
2. Ask: Why join the two sensors?
   Answer: One drifts and the other is shaky. Together they’re good.

## R35. Touch, force and current

Robotics course, part 5: Senses

### The idea

Robots can feel too. A simple switch in the bumper says, I hit something. A force sensor says how hard. Even the motor’s current tells you: if it jumps up, something is in the way.

### Picture it

Pushing a door in the dark. You feel it before you see it.

### Good to know

- A bumper switch is cheap and saves robots.
- A load cell measures weight.
- Motor current rises with load.
- Touch skin on fingers is a big research field.

### A real example

A gripper closes until the current jumps. Then it stops. It holds the cup and doesn’t crush it.

### What people get wrong

People add ten cameras and no bumper.

### Check questions

1. Ask: What can rising motor current tell you?
   Answer: Something is blocking or loading the motor.
2. Ask: What is the cheapest crash sensor?
   Answer: A bumper switch.

## R36. Where am I outdoors

Robotics course, part 5: Senses

### The idea

GPS gives a place on Earth, usually within a few metres. That’s fine for a map and bad for parking. RTK GPS uses a second fixed station and can reach a few centimetres. Indoors, GPS mostly fails.

### Picture it

Knowing your street and not your chair.

### Good to know

- It needs open sky.
- Tall buildings and trees confuse it.
- It gives position but not direction when you stand still.
- Join it with wheels and an IMU.

### A real example

A farm robot uses RTK to drive between two rows of plants.

### What people get wrong

People plan an indoor robot with GPS.

### Check questions

1. Ask: How exact is normal GPS?
   Answer: A few metres.
2. Ask: What does RTK add?
   Answer: A fixed station that brings it to a few centimetres.

## R37. Joining sensors together

Robotics course, part 5: Senses

### The idea

Every sensor lies a little, each in its own way. Sensor fusion joins them so the mistakes cancel. The best known method is the Kalman filter. It guesses, measures, and trusts each one by how reliable it is.

### Picture it

Three friends tell you the time. One’s watch is always slow. You learn whom to believe.

### Good to know

- Guess first, then correct.
- Wheels are good for short times, GPS for long times.
- A complementary filter is the simple beginner version.
- Fusion can’t fix a broken sensor.

### A real example

Wheels say I moved one metre. The lidar says ninety centimetres. The filter says about ninety two.

### What people get wrong

People simply average. A good sensor should count more.

### Check questions

1. Ask: What is sensor fusion?
   Answer: Joining sensors so their mistakes cancel.
2. Ask: What does a Kalman filter do first, guess or measure?
   Answer: It guesses, then corrects with the measurement.

## R38. Arduino, ESP32 and Raspberry Pi

Robotics course, part 6: Brains and code

### The idea

An Arduino Uno is simple and tough, best for first steps. An ESP32 is faster and has WiFi and Bluetooth, for little money. A Raspberry Pi is a full small computer that runs Linux, for cameras and heavy work.

### Picture it

A calculator, a smart watch and a laptop.

### Good to know

- Uno and ESP32 are microcontrollers: they run one program at once when powered.
- The classic Uno works at five volts, the ESP32 at three point three.
- A Pi must start up and shut down properly.
- Big robots use both kinds together.

### A real example

The Pi sees the ball. The ESP32 runs the wheels.

### What people get wrong

People use a Pi to blink a light, or an Uno to see faces.

### Check questions

1. Ask: Which board has WiFi and costs little?
   Answer: The ESP32.
2. Ask: Which one is a full computer?
   Answer: The Raspberry Pi.

## R39. Pins: in, out, analog

Robotics course, part 6: Brains and code

### The idea

A board talks through pins. An output pin can be on or off. An input pin can read on or off. Some pins read a smooth value and some can do PWM. You tell the code what each pin is before you use it.

### Picture it

Doors of a shop. Some are entrances, some exits.

### Good to know

- A pin gives only a few milliamps.
- A button needs a pull up or pull down resistor so it doesn’t float.
- Boards have pull ups inside that you can turn on.
- Some ESP32 pins are only inputs, or matter at start up.

### A real example

A button without a pull up reads on and off by itself, like a ghost is pressing it.

### What people get wrong

People connect a motor to a pin. A pin is a finger, not a muscle.

### Check questions

1. Ask: What does a pull up resistor do?
   Answer: It gives the pin a clear state when nothing presses it.
2. Ask: Can a pin drive a motor?
   Answer: No, use a driver.

## R40. The robot program

Robotics course, part 6: Brains and code

### The idea

Robot code has two parts. Setup runs once. Loop runs forever. In the loop you read sensors, decide, and move. The loop must stay quick, because a sleeping brain can’t see a wall.

### Picture it

A guard walking the same round all night.

### Good to know

- Avoid long waits in the loop.
- Check the clock instead of using delay.
- Print values so you can see what it thinks.
- Change one thing at a time.

### A real example

A delay of two seconds means the robot is blind for two seconds.

### What people get wrong

People fill the loop with delays, and the robot hits things.

### Check questions

1. Ask: Which part runs once?
   Answer: Setup.
2. Ask: Why avoid long delays?
   Answer: The robot can’t sense or react while it waits.

## R41. State machines

Robotics course, part 6: Brains and code

### The idea

A state machine is a list of moods and the rules for changing between them. The robot is always in one state. It makes behaviour clear and easy to fix.

### Picture it

Traffic lights. Green, yellow, red, and always in that order.

### Good to know

- Name each state.
- Write what makes it leave.
- Have a safe state for errors.
- Print the state when it changes.

### A real example

States: search, go to ball, grab, go home. If it loses the ball, back to search.

### What people get wrong

People write twenty ifs that fight each other.

### Check questions

1. Ask: How many states is the robot in at one time?
   Answer: One.
2. Ask: What state should every robot have for errors?
   Answer: A safe one, usually stop.

## R42. How parts talk: serial, I2C and SPI

Robotics course, part 6: Brains and code

### The idea

Chips talk over a few wires. Serial, or UART, joins two devices. I2C joins many devices on two wires, each with its own address. SPI is faster but needs more wires. CAN is the tough one in cars and big robots.

### Picture it

A phone call, a classroom where the teacher calls names, a fast private line, and a radio in a noisy factory.

### Good to know

- Serial: cross the send and receive wires.
- I2C: two parts with the same address will clash.
- SPI: good for screens and memory cards.
- Both sides of serial need the same speed.

### A real example

Your screen and your IMU share the same two wires, because their addresses differ.

### What people get wrong

People connect send to send. Then both talk and nobody listens.

### Check questions

1. Ask: Which one uses addresses on two wires?
   Answer: I2C.
2. Ask: How do you connect two serial devices?
   Answer: Send to receive, and receive to send.

## R43. Finding faults

Robotics course, part 6: Brains and code

### The idea

Good builders aren’t people who make no mistakes. They find them fast. Check power first, then wires, then one part alone with the simplest code. Halve the problem each time.

### Picture it

The lights go out at home. You check the main switch before you open the lamp.

### Good to know

- Look, smell and touch: is something hot?
- Measure the power at the part, not at the battery.
- Test each part alone.
- Go back to the last version that worked.

### A real example

The robot resets when it starts moving. The motors pull the voltage down. Give the brain its own supply.

### What people get wrong

People change five things at once and then don’t know what fixed it.

### Check questions

1. Ask: What do you check first?
   Answer: Power.
2. Ask: The robot resets when the motors start. What’s likely?
   Answer: The motors pull the voltage down.

## R44. Talking to a robot from your phone

Robotics course, part 6: Brains and code

### The idea

With WiFi or Bluetooth your phone can be the remote and the screen. The ESP32 can even host its own small web page with buttons. Always plan what happens when the link is lost.

### Picture it

A kite. If the string breaks, it must come down gently.

### Good to know

- WiFi has more range and speed, Bluetooth is simple and close.
- MQTT is a light way to send small messages.
- Stop the motors if no message comes for half a second.
- Put a password on it.

### A real example

Your phone’s battery dies, and the robot stops by itself. That’s a failsafe.

### What people get wrong

People forget the failsafe until the robot is in the pond.

### Check questions

1. Ask: What is a failsafe?
   Answer: A safe action when something goes wrong, like stopping when the signal is lost.
2. Ask: Which is simpler for close range?
   Answer: Bluetooth.

## R45. Open loop and closed loop

Robotics course, part 7: Control: moving well

### The idea

Open loop means you give an order and hope. Closed loop means you measure the result and correct it. Nearly every good robot uses closed loop, also called feedback.

### Picture it

Showering with your eyes closed on an old tap, against feeling the water and turning the tap.

### Good to know

- The wanted value is called the setpoint.
- The difference is called the error.
- Feedback fixes slopes, weak batteries and wind.
- Slow feedback makes a robot shake.

### A real example

Drive for three seconds is open loop. Drive until the encoder says one metre is closed loop.

### What people get wrong

People tune open loop times for hours, then the battery gets low and it’s all wrong.

### Check questions

1. Ask: What is error in control?
   Answer: The difference between what you want and what you have.
2. Ask: What does closed loop add?
   Answer: Measuring the result and correcting it.

## R46. PID in plain words

Robotics course, part 7: Control: moving well

### The idea

PID is the most used controller in the world. P reacts to how wrong you are now. I reacts to error that has stayed for a long time. D reacts to how fast the error is changing, and it calms the move.

### Picture it

Parking a car. P: far away, press more. D: coming in fast, ease off. I: still a bit short after a while, creep forward.

### Good to know

- P too high makes it swing.
- I removes the last small error, but too much makes it overshoot.
- D calms swings but hates noise.
- Many robots work well with only P and D.

### A real example

A line follower with only P wiggles. Add a little D and it glides.

### What people get wrong

People start with all three. Start with P only.

### Check questions

1. Ask: Which part looks at the error now?
   Answer: P.
2. Ask: Which part calms the swinging?
   Answer: D.

## R47. Tuning a PID

Robotics course, part 7: Control: moving well

### The idea

Set I and D to zero. Raise P until it reaches quickly and just starts to swing. Add D until the swing is gone. If a small error stays, add a tiny I. Change one number at a time.

### Picture it

Salt, then lemon, then a little sugar. Taste each time.

### Good to know

- Write every try down.
- Test with a full and a low battery.
- Limit the output, so it can’t go mad.
- Limit the I part too, so it can’t build up while stuck.

### A real example

P two, swings. P one point five and D zero point three, smooth. Write it in the notebook.

### What people get wrong

People copy numbers from the internet. Your robot has its own weight and motors.

### Check questions

1. Ask: Which one do you tune first?
   Answer: P.
2. Ask: Why not copy someone’s numbers?
   Answer: Every robot has its own weight, motors and friction.

## R48. Smooth motion

Robotics course, part 7: Control: moving well

### The idea

Going from zero to full speed at once makes wheels slip and arms shake. Plan the speed instead. Speed up, cruise, slow down. This is called a motion profile.

### Picture it

A good bus driver. Nobody falls.

### Good to know

- The simple one is called trapezoid, from the shape of its graph.
- Softer still is the S curve.
- Limit the acceleration, not only the speed.
- Smooth moves also save motors and battery.

### A real example

The arm reached the cup faster when it moved softer, because it stopped shaking.

### What people get wrong

People think smooth means slow.

### Check questions

1. Ask: What are the three parts of a simple motion profile?
   Answer: Speed up, cruise and slow down.
2. Ask: Why do wheels slip at the start?
   Answer: The speed jumps too suddenly.

## R49. Beyond PID

Robotics course, part 7: Control: moving well

### The idea

Harder robots need to think ahead. Feedforward adds the push you know you’ll need, like holding an arm against gravity. Model predictive control plans a few moments ahead again and again. It’s used in walking robots and cars.

### Picture it

PID looks at the road under the bonnet. Predictive control looks at the next bend.

### Good to know

- Feedforward plus PID is a strong and simple mix.
- Predictive control needs a model and computing power.
- Walking robots often join it with learning.
- Use the simplest thing that works.

### A real example

To hold a one kilo arm level you already know the torque. Give it at once and let PID fix the rest.

### What people get wrong

People jump to difficult maths before a good PID.

### Check questions

1. Ask: What does feedforward do?
   Answer: It adds the push you already know is needed.
2. Ask: What does predictive control do?
   Answer: It plans a short time ahead, again and again.

## R50. Frames: whose left is it

Robotics course, part 8: The maths of moving

### The idea

Every part of a robot has its own view of the world, called a frame. The camera has one, the base has one, the gripper has one. To pick up a cup, the robot must change the cup’s place from the camera’s view into the gripper’s.

### Picture it

Two people facing each other. My left is your right.

### Good to know

- A frame is a point and three directions.
- Changing between frames is called a transform.
- Robots use x forward, y left, z up in many systems.
- Most strange arm errors are frame errors.

### A real example

The camera says the cup is thirty centimetres ahead. The camera sits ten centimetres in front of the base. So it’s forty centimetres from the base.

### What people get wrong

People mix centimetres with metres, or degrees with radians.

### Check questions

1. Ask: What is a frame?
   Answer: A point of view: a place and directions things are measured from.
2. Ask: What changes one frame into another?
   Answer: A transform.

## R51. Where a wheeled robot is

Robotics course, part 8: The maths of moving

### The idea

By counting wheel turns the robot can guess where it is. This is odometry. If both wheels move the same, it went straight. If the right one moves more, it turned left. Small errors add up with distance.

### Picture it

Walking blindfolded in a hall and counting steps.

### Good to know

- The pose is x, y and the angle.
- The angle error hurts the most.
- Measure wheel size and wheel distance well.
- Correct it with a camera or lidar from time to time.

### A real example

After a ten metre square the robot thinks it’s home, but it’s half a metre off.

### What people get wrong

People trust odometry for an hour.

### Check questions

1. Ask: The right wheel moves more than the left. Which way did it turn?
   Answer: Left.
2. Ask: What is a pose?
   Answer: Position and the direction it faces.

## R52. Forward kinematics

Robotics course, part 8: The maths of moving

### The idea

Forward kinematics answers this: if I know every joint angle, where is the hand? You start at the base and add each arm piece in turn. There’s always one clear answer.

### Picture it

Follow a route: two steps, turn right, three steps. You know exactly where you end.

### Good to know

- You need the lengths and the angles.
- With two joints it’s school trigonometry.
- With six joints software does it.
- It’s the easy direction.

### A real example

Two pieces of ten centimetres, both straight: the hand is twenty centimetres away. Bend the elbow ninety degrees, and it’s about fourteen.

### What people get wrong

People measure angles from the wrong zero.

### Check questions

1. Ask: What does forward kinematics find?
   Answer: The hand’s place from the joint angles.
2. Ask: How many answers does it have?
   Answer: One.

## R53. Inverse kinematics

Robotics course, part 8: The maths of moving

### The idea

Inverse kinematics is the other way round: I want the hand here, so what angles do I need? It’s harder. There may be two answers, many answers or none.

### Picture it

Touch your nose. You can do it with your elbow high or low.

### Good to know

- Out of reach means no answer.
- Elbow up and elbow down are two answers.
- At some poses the arm loses a direction, called a singularity.
- Software such as MoveIt solves it for you.

### A real example

You say, go to this cup. The software gives six angles and the arm moves.

### What people get wrong

People forget to check that the arm won’t hit itself or the table on the way.

### Check questions

1. Ask: What does inverse kinematics find?
   Answer: The joint angles for a wanted hand position.
2. Ask: Can it have no answer?
   Answer: Yes, when the place is out of reach.

## R54. Planning a path without crashing

Robotics course, part 8: The maths of moving

### The idea

Motion planning finds a way from here to there without hitting things. Some methods draw a grid and search it, like A star. Others throw random points and join the free ones, like RRT, which is good for arms.

### Picture it

Finding a path through a crowded market.

### Good to know

- A star is good for maps.
- RRT is good when there are many joints.
- First find a path, then smooth it.
- Leave a safety gap around things.

### A real example

A vacuum uses a grid. A six joint arm uses random sampling.

### What people get wrong

People plan for the hand and forget the elbow.

### Check questions

1. Ask: Which is good for a flat map?
   Answer: A star.
2. Ask: Which is good for arms with many joints?
   Answer: RRT, or random sampling.

## R55. Computer vision basics

Robotics course, part 9: Seeing and finding the way

### The idea

Computer vision turns pictures into facts. Classification says what is in the picture. Detection says what and where, with a box. Segmentation marks the exact pixels. Pose estimation finds the angle of the thing.

### Picture it

Dog. Dog there. This exact shape is the dog. The dog looks left.

### Good to know

- OpenCV is the classic free toolbox.
- YOLO is a famous family of fast detectors.
- Simple colour finding is often enough.
- Try it in many lights.

### A real example

To sort red and green tomatoes, first try colour. Only use AI if colour fails.

### What people get wrong

People train a big network for a job that a colour check can do.

### Check questions

1. Ask: What does detection add to classification?
   Answer: Where the thing is.
2. Ask: What marks exact pixels?
   Answer: Segmentation.

## R56. Teaching a robot to see your things

Robotics course, part 9: Seeing and finding the way

### The idea

To detect your own objects, take photos, draw boxes, train a ready made model a bit more and test it on new photos. This is called fine tuning. A few hundred varied photos is a good start.

### Picture it

Showing a new helper your shop. He already knows what a bottle is. You only show him yours.

### Good to know

- Vary the light, angle and background.
- Keep some photos for testing only.
- Add photos of the mistakes.
- Small models can run on the robot.

### A real example

It thinks your hand is a bottle. Add fifty photos with hands and no bottles.

### What people get wrong

People take three hundred photos on the same table. It learned the table.

### Check questions

1. Ask: What does fine tuning mean here?
   Answer: Training a ready model a bit more on your own photos.
2. Ask: Why vary the background?
   Answer: So it learns the object and not the table.

## R57. SLAM: map and place together

Robotics course, part 9: Seeing and finding the way

### The idea

SLAM means simultaneous localization and mapping. The robot draws a map and finds itself in it at the same time. When it sees a place again, it fixes old errors. That’s called loop closure.

### Picture it

You enter a dark house with a torch and a pencil.

### Good to know

- Lidar SLAM is steady indoors.
- Visual SLAM uses cameras.
- Long empty corridors confuse it.
- Moving people should not go into the map.

### A real example

A robot vacuum’s first slow round is SLAM. After that it knows the house.

### What people get wrong

People expect a perfect map on the first try. Drive slowly and close the loop.

### Check questions

1. Ask: What does SLAM do at the same time?
   Answer: It makes a map and finds itself in it.
2. Ask: What is loop closure?
   Answer: Seeing a known place again and correcting errors.

## R58. Navigation

Robotics course, part 9: Seeing and finding the way

### The idea

Navigation joins it all. A map, my place in it, a goal, a global path, and a local planner that avoids surprises. If it gets stuck, it has recovery moves.

### Picture it

Google Maps plus your own eyes.

### Good to know

- Global planner: the whole route.
- Local planner: the next few seconds.
- Costmap: areas near walls cost more.
- Recovery: back up, turn, try again, ask for help.

### A real example

A chair appears. The global route stays the same and the local planner goes round the chair.

### What people get wrong

People tune the route when the problem is bad localization.

### Check questions

1. Ask: Which planner handles a new chair?
   Answer: The local planner.
2. Ask: What is a costmap?
   Answer: A map that says which places are risky to drive.

## R59. Self driving cars

Robotics course, part 9: Seeing and finding the way

### The idea

A self driving car does the same loop: sense, guess what others will do, plan, control. The hard part isn’t staying in the lane. It’s rare strange events. Levels go from zero to five, by how much the car does alone.

### Picture it

Learning to drive takes a month. Learning every strange thing on Indian roads takes a life.

### Good to know

- Level two helps but you must watch.
- Level four drives alone inside certain areas.
- Some use lidar and maps, some mostly cameras.
- Robotaxis run in some cities, not everywhere.

### A real example

A cow lies in the road, a man waves with a cloth, and the lane lines are gone.

### What people get wrong

People hear autopilot and stop watching the road.

### Check questions

1. Ask: At which level must you still watch?
   Answer: Level two.
2. Ask: What is the hardest part?
   Answer: Rare and strange events.

## R60. What ROS is

Robotics course, part 10: ROS and simulation

### The idea

ROS means Robot Operating System, but it isn’t an operating system like Windows. It’s a free set of tools that lets the parts of a robot program talk to each other, plus ready made parts for maps, arms and cameras. Today you learn ROS 2.

### Picture it

A post office for robot parts.

### Good to know

- The newest long term version in 2026 is called Lyrical Luth, supported until May 2031.
- It fits Ubuntu 26.04.
- The version before, Jazzy, is supported until May 2029 and has more ready packages today.
- You write in Python or C plus plus.

### A real example

You add a new lidar. Its driver sends the standard message, and your map program works without changes.

### What people get wrong

People start ROS on day one. Build a simple robot first, so you know what problem it solves.

### Check questions

1. Ask: Is ROS an operating system like Windows?
   Answer: No, it’s a set of tools and messages for robots.
2. Ask: Which languages do you use?
   Answer: Python and C plus plus.

## R61. Nodes, topics, services and actions

Robotics course, part 10: ROS and simulation

### The idea

A node is one small program. A topic is a channel where nodes send messages all the time. A service is a quick question and answer. An action is a long job with progress, which you can cancel.

### Picture it

Topic is radio. Service is a phone call. Action is ordering food and watching the rider come.

### Good to know

- Camera pictures go on a topic.
- Reset the counter is a service.
- Drive to the kitchen is an action.
- Nodes don’t need to know each other.

### A real example

The camera node publishes. The face finder and the recorder both listen. The camera doesn’t care.

### What people get wrong

People use a service for a job that takes a minute. Use an action.

### Check questions

1. Ask: Which one is for a long job with progress?
   Answer: An action.
2. Ask: Which one is like radio?
   Answer: A topic.

## R62. Simulation first

Robotics course, part 10: ROS and simulation

### The idea

A simulator is a game world with real physics. You can crash a thousand times for free. Gazebo is the classic one with ROS. MuJoCo is quick and good for learning. Isaac Sim, from Nvidia, looks very real and needs a strong graphics card.

### Picture it

A flight simulator for robots.

### Good to know

- The robot is described in a file, often called URDF.
- You can speed up time.
- You can test dangerous things safely.
- Start in a browser simulator for electronics.

### A real example

You teach the arm to pick up a cube a thousand times tonight, and nothing breaks.

### What people get wrong

People think it will work the same in real life. It won’t, at first.

### Check questions

1. Ask: Name one simulator.
   Answer: Gazebo, MuJoCo or Isaac Sim.
2. Ask: What is a URDF?
   Answer: A file that describes the robot’s parts and joints.

## R63. From simulation to the real world

Robotics course, part 10: ROS and simulation

### The idea

What works in simulation often fails in real life. This is the sim to real gap. Floors are slippery, motors are late, light changes. A main cure is domain randomization: change everything in the simulator so the real world looks like just one more change.

### Picture it

Practise cricket on ten different pitches, and the eleventh is no surprise.

### Good to know

- Change friction, weight, light, colours and delays.
- Measure your real motors and copy them.
- Fine tune with a little real data.
- Start slow with a stop button.

### A real example

A walking robot trained on ice, sand and slopes in simulation handles a wet floor.

### What people get wrong

People make the simulator prettier. Correct physics matters more than beauty.

### Check questions

1. Ask: What is the sim to real gap?
   Answer: Things that work in simulation but fail in reality.
2. Ask: What is domain randomization?
   Answer: Changing the simulation a lot, so the robot can handle surprises.

## R64. Why robots learn

Robotics course, part 11: Robots that learn

### The idea

You can write code for a robot that puts the same part in the same place. You can’t write rules for folding every shirt. So people let robots learn from examples, from practice, or from both.

### Picture it

You can write how to turn a key. You can’t write how to ride a bicycle.

### Good to know

- Imitation: copy a person.
- Reinforcement: try and get rewards.
- Foundation models: a large base trained on many robots.
- Classic control is still used underneath.

### A real example

A factory arm welds with fixed code. A kitchen robot needs learning, because no two kitchens are the same.

### What people get wrong

People use learning where three lines of code would do.

### Check questions

1. Ask: Name two ways robots learn.
   Answer: Imitation and reinforcement.
2. Ask: When is fixed code better?
   Answer: When the job is the same every time.

## R65. Imitation learning

Robotics course, part 11: Robots that learn

### The idea

You move the robot by hand or with a second arm, and it records what it saw and what you did. Then a model learns to do the same from the camera pictures. Around fifty good examples can be enough for one simple task.

### Picture it

Holding a child’s hand while writing the first letters.

### Good to know

- The common setup is a leader arm you move and a follower arm that copies.
- Good, varied examples beat many careless ones.
- ACT is a well known method for beginners.
- It fails when it sees something very new.

### A real example

Fifty times you put the cube in the box from different places. Then it does it alone.

### What people get wrong

People record fifty identical tries. Move the cube around.

### Check questions

1. Ask: About how many examples can be enough for one simple task?
   Answer: About fifty.
2. Ask: Why vary the examples?
   Answer: So it can handle new positions.

## R66. Reinforcement learning for robots

Robotics course, part 11: Robots that learn

### The idea

The robot tries things and gets points. More points for good moves. Usually it’s done in simulation with thousands of copies at once. This is how many four legged robots learned to walk so well.

### Picture it

Training a dog with treats, but with four thousand dogs at the same time.

### Good to know

- The points rule is called the reward.
- The behaviour it learns is called the policy.
- Robots cheat if the reward has a hole.
- Then you move it carefully to the real robot.

### A real example

Reward for speed only, and it learned to fall forward. That’s fast too.

### What people get wrong

People write a reward and forget to say, stay upright and be gentle.

### Check questions

1. Ask: What is a policy?
   Answer: The learned behaviour: what to do in each situation.
2. Ask: Why do robots cheat?
   Answer: Because they follow the reward exactly, even if it has a hole.

## R67. Vision, language, action models

Robotics course, part 11: Robots that learn

### The idea

A VLA model takes camera pictures and your words, and gives out movements. It’s built from a model that already understands pictures and language. So it can follow, put the red cup next to the plate, even with a cup it never saw in robot training.

### Picture it

A person who can read and see, and is now learning to use new hands.

### Good to know

- RT 2 from Google in 2023 made the idea famous.
- Physical Intelligence, Nvidia’s GROOT and Gemini Robotics are well known names.
- Some, like SmolVLA, are open and small.
- They still need extra examples for your robot.

### A real example

You say, clear the table, and it plans small moves: cup first, then plate.

### What people get wrong

People think it works in any home. Success drops a lot in new places.

### Check questions

1. Ask: What goes into a VLA, and what comes out?
   Answer: Pictures and words go in. Movements come out.
2. Ask: Do they work everywhere already?
   Answer: No, success drops in new places.

## R68. Data: the bottleneck of robotics

Robotics course, part 11: Robots that learn

### The idea

Chatbots learned from the whole internet. There’s no internet of robot movements. So teams collect data by controlling robots, by filming people’s hands, and by simulation. Whoever has good data gets good robots.

### Picture it

Learning to swim from books. Someone has to get wet.

### Good to know

- One hour of teleoperation gives one hour of data.
- Data from different robots can be shared.
- Human videos help, but they have no motor signals.
- Failures are useful data too.

### A real example

Many universities put their robot data together in a set called Open X Embodiment.

### What people get wrong

People think a bigger model fixes everything.

### Check questions

1. Ask: Why is robot data rare?
   Answer: There’s no internet full of robot movements. It must be collected.
2. Ask: Name one way to collect it.
   Answer: Teleoperation, filming people or simulation.

## R69. World models

Robotics course, part 11: Robots that learn

### The idea

A world model lets a robot imagine what will happen next if it does something. It can try ten ideas in its head and do the best one. It can also make practice worlds for training.

### Picture it

Before you jump over a puddle, you see the jump in your mind.

### Good to know

- It predicts the next pictures or states.
- It can save real practice time.
- Errors grow the further ahead it looks.
- It’s a very active research field.

### A real example

The robot imagines pushing the glass from the left. It falls. It imagines from the right. It’s fine.

### What people get wrong

People think a nice looking video means correct physics.

### Check questions

1. Ask: What does a world model predict?
   Answer: What will happen next after an action.
2. Ask: What happens when it looks far ahead?
   Answer: The errors grow.

## R70. AI as the robot’s planner

Robotics course, part 11: Robots that learn

### The idea

A language model can break a big request into steps, choose the robot’s ready skills and talk to people. The fast movements are done by other controllers. One slow thinker, one fast body.

### Picture it

The captain and the rowers.

### Good to know

- The planner may think once a second or slower.
- The motor control runs hundreds of times a second.
- Give the planner a list of allowed skills.
- Check each step before it moves.

### A real example

Make tea becomes: go to kitchen, find kettle, fill, switch on. Each one is a tested skill.

### What people get wrong

People connect a chatbot straight to the motors. Never do that.

### Check questions

1. Ask: Which part is fast, the planner or the motor control?
   Answer: The motor control.
2. Ask: Why give a list of allowed skills?
   Answer: So it can only do safe, tested things.

## R71. Factory arms and cobots

Robotics course, part 12: Kinds of robots

### The idea

Factory arms are strong, fast and very exact, and they work behind fences. Cobots are made to work near people. They’re slower and stop when they touch something. Both do the same moves thousands of times.

### Picture it

A racing bull behind a fence, and a calm horse beside you.

### Good to know

- Common jobs: welding, painting, moving, packing.
- They repeat within a fraction of a millimetre.
- Most of the cost is the whole setup, not only the arm.
- A cobot with a knife in its hand isn’t safe.

### A real example

A small factory rents a cobot to load a machine at night.

### What people get wrong

People say, it’s a cobot, so it’s safe. The tool and the job decide.

### Check questions

1. Ask: What is a cobot?
   Answer: A robot arm made to work near people.
2. Ask: Is every cobot job safe?
   Answer: No, it depends on the tool and the job.

## R72. Mobile robots

Robotics course, part 12: Kinds of robots

### The idea

Mobile robots move things in warehouses, hospitals and hotels. Older ones follow lines or magnets on the floor. Newer ones build a map and find their own way.

### Picture it

A tram and a taxi.

### Good to know

- AGV follows a fixed path.
- AMR plans its own path.
- They drive to the charger by themselves.
- People, lifts and doors are the hard part.

### A real example

In a warehouse the shelf comes to the worker, not the worker to the shelf.

### What people get wrong

People buy the robot and forget the WiFi, the floor and the doors.

### Check questions

1. Ask: What is the difference between AGV and AMR?
   Answer: An AGV follows a fixed path. An AMR plans its own.
2. Ask: What is often hard for them?
   Answer: People, lifts and doors.

## R73. Drones

Robotics course, part 12: Kinds of robots

### The idea

A quadcopter has four propellers. Two turn one way and two the other, so it doesn’t spin. To move, it changes the speed of each. An IMU and a quick controller keep it level hundreds of times a second.

### Picture it

A tray balanced on four fingers.

### Good to know

- Faster on all four: up.
- Slower in front: it leans and flies forward.
- Flight time is often around twenty to thirty minutes.
- In India check the drone rules on the Digital Sky site before you fly.

### A real example

Farmers use drones to spray, and builders use them to check roofs.

### What people get wrong

People fly near airports, crowds or cables. That’s dangerous and often illegal.

### Check questions

1. Ask: Why do two propellers turn the other way?
   Answer: So the drone doesn’t spin.
2. Ask: How does it fly forward?
   Answer: It leans forward by slowing the front propellers.

## R74. Legged robots

Robotics course, part 12: Kinds of robots

### The idea

Four legged robots walk on stairs, stones and grass. They learned mostly in simulation. Two legged ones are harder, because they’re always close to falling.

### Picture it

A table and a broom standing on your hand.

### Good to know

- Good for inspection where wheels fail.
- They use more energy than wheels.
- Motors must be strong and give way softly.
- They balance many times a second.

### A real example

A robot dog walks through a power plant each night and reads the meters.

### What people get wrong

People use legs where a wheel would do.

### Check questions

1. Ask: Why are two legs harder than four?
   Answer: It’s always close to falling.
2. Ask: Where are robot dogs useful?
   Answer: Inspection on stairs and rough ground.

## R75. Humanoids: hope and truth

Robotics course, part 12: Kinds of robots

### The idea

Humanoids are shaped like us, because our world is made for our shape. At the end of 2026 thousands have been shipped, mostly by Chinese companies. Many go to research, teaching and shows. Useful work is still mostly simple and in pilots.

### Picture it

The first cars. Noisy, costly, often broken, and still the start of something.

### Good to know

- The body is now affordable, the skill isn’t ready.
- Hands are the hardest part.
- A battery often lasts only a few hours.
- Ask if it’s autonomous, how fast compared with a person, and how often it fails.

### A real example

A humanoid moves boxes in a car factory. A simple conveyor may still be cheaper.

### What people get wrong

People see a dance video and expect a home helper. Dancing is easier than washing dishes.

### Check questions

1. Ask: Why build robots in human shape?
   Answer: Our world is made for human shape.
2. Ask: What is the hardest part?
   Answer: The hands, and doing useful work reliably.

## R76. Robots for medicine, farms and space

Robotics course, part 12: Kinds of robots

### The idea

Robots go where hands shake, backs hurt or people can’t go. A surgery robot is controlled by a doctor and makes his moves smaller and steadier. Farm robots weed and pick. On Mars, signals take minutes, so the rover decides many things alone.

### Picture it

A steady hand, a tireless back, and a brave explorer.

### Good to know

- Most surgery robots don’t operate by themselves.
- Fruit is hard: soft, hidden and all different.
- The signal to Mars takes about three to twenty two minutes one way.
- India’s Chandrayaan 3 put a rover near the Moon’s south pole in 2023.

### A real example

The Pragyan rover rolled slowly on the Moon while people in India checked each move.

### What people get wrong

People think the surgery robot is the doctor.

### Check questions

1. Ask: Who controls most surgery robots?
   Answer: A doctor.
2. Ask: Why must a Mars rover decide alone?
   Answer: Signals take minutes to arrive.

## R77. Robot safety

Robotics course, part 13: Working safely and seriously

### The idea

A robot doesn’t know it’s hurting you. So safety must be built in. Have a stop button that cuts the power. Keep force and speed low near people. Expect the code to fail one day.

### Picture it

A strong, blind worker who follows orders exactly.

### Good to know

- The emergency stop must cut motor power, not only ask the software.
- Lift the wheels off the table on the first test.
- Tie back hair and wear glasses when things spin.
- The main standard for factory robots, ISO 10218, was updated in 2025.

### A real example

First test of a new arm: slow speed, hand on the stop button, nobody in reach.

### What people get wrong

People test new code at full speed, with their face close to it.

### Check questions

1. Ask: What must an emergency stop do?
   Answer: Cut the power to the motors.
2. Ask: What should you do on the first test of a car robot?
   Answer: Lift its wheels off the table and go slow.

## R78. Making it reliable

Robotics course, part 13: Working safely and seriously

### The idea

A demo works once. A product works on a rainy Monday with a tired user. Reliability comes from testing many times, writing down failures and fixing the most common one first.

### Picture it

A singer in the bathroom, and a singer on tour.

### Good to know

- Run it one hundred times and count.
- Ninety five percent sounds good, but it means five failures in every hundred.
- Make it easy to repair.
- Fail safely and say what’s wrong.

### A real example

Forty of fifty failures were a loose cable. A two rupee clip fixed most of them.

### What people get wrong

People add features before the first one works a hundred times.

### Check questions

1. Ask: How many failures in a hundred runs is ninety five percent?
   Answer: Five.
2. Ask: Which fault do you fix first?
   Answer: The most common one.

## R79. Working with robotics in India

Robotics course, part 13: Working safely and seriously

### The idea

You can work in many ways: building machines for small factories, farm tools, teaching kits, drones, repair, or software for robots others make. Local problems are your advantage, because big companies don’t see them.

### Picture it

A key made for one lock.

### Good to know

- Talk to ten people with the problem first.
- Mix ready parts with your own code.
- A simple reliable machine sells better than a clever one.
- Service and spare parts are half the business.

### A real example

A small fish shop needs a cheap cold box that warns the owner’s phone when it gets warm. That’s sensors, WiFi and a siren.

### What people get wrong

People build a humanoid when the customer needs a conveyor.

### Check questions

1. Ask: What is your advantage at home?
   Answer: You know local problems.
2. Ask: What sells better, clever or reliable?
   Answer: Reliable.

## R80. How to master robotics

Robotics course, part 13: Working safely and seriously

### The idea

Mastery comes from many small robots, not one big dream. Build, break, find out why, write it down, build again. Every few months do a bigger one that joins what you learned. And teach it to someone.

### Picture it

A cricketer in the nets. Thousands of balls.

### Good to know

- One small build each week.
- One bigger build every three months.
- Read other people’s code and copy a robot once.
- Show your work online, with the failures too.

### A real example

A year could be: line follower, balancing robot, mapping robot in simulation, and an arm that learns.

### What people get wrong

People watch robot videos and call it learning.

### Check questions

1. Ask: What builds mastery?
   Answer: Many small builds and learning from failures.
2. Ask: What should you do every few months?
   Answer: A bigger project that joins what you learned.
