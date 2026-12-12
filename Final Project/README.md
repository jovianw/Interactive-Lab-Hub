# Final Project: Chaos, Hazards, Unity, Duress

**Team (Group 6):** Elliott Kalt (esk226), Jovian Wang (jlw457), Alexa Yang (ay482)

A cooperative communication game played on laser-cut cube controllers. Each cube holds a linked Raspberry Pi, a small screen and a variety of input sensors. Each player's screen shows an order for another player's cube, so players have to shout across the table while listening for orders meant for them.

The game is inspired by the cooperative mobile game Spaceteam. We recreated this game on networked Raspberry Pis, built cube controller casings to house the electronics, and leveraged playtests to fine tune the game.

What the finished system does:

- **Six kinds of input across two handheld controllers.** A joystick, a push button, a rotary knob, capacitive touch pads, a distance sensor that reads a hovering hand, and a camera that recognizes hand gestures.
- **Orders that combine inputs.** In later rounds an order can ask for two inputs held at once on the same cube, such as pinching at the camera while holding the joystick left.
- **Feedback on three channels.** The screen shows the order and a live readout of the cube's own sensors, a green or red border flashes on both players' screens, and a speaker inside each cube plays sound effects.
- **Ten rounds that change the rules.** Typos, shaking, fading and mirrored text, two-input orders, half-time rounds, and hazards that interrupt the whole crew.
- **A modular controller.** Each input has its own face, all cut from one file, and the software detects whatever is plugged in, so a cube can be reconfigured by swapping a face and a sensor.

[![Click to download video](imgs/playtest-preview.jpg)](imgs/playtest.mp4)

| Deliverable                         | Where                                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------------------- |
| 1. Project plan                     | [Part 1](#1-project-plan)                                                              |
| 2. Functioning project              | [Part 2](#2-functioning-project)                                                       |
| 3. Documentation of design process  | [Part 3](#3-design-process)                                                            |
| 4. Archive of code and design files | [Part 4](#4-code-and-design-files), [spaceteam/](spaceteam/), [enclosure/](enclosure/) |
| 5. Video of testing                 | [Testing](#testing) in Part 3, [imgs/playtest.mp4](imgs/playtest.mp4)                  |

---

## 1. Project Plan

### Big idea

A cooperative multiplayer game inspired by Spaceteam. Each player has their own controller, a cube with a screen and a set of inputs (joystick, button, touch pads, rotary knob, a distance sensor, and a camera that reads hand gestures). Each player's screen shows the instruction for another player's cube, so the only way to finish a task is to tell the right person what to do, and to listen for what you have to do yourself. Every task has a time limit. The game gets harder because the tasks get more complicated while the time to do them gets shorter.

Three complications that make tasks progressively more challenging:

- **Tasks that need two actions at once.** From round 6, some orders ask for two inputs held together ("HOLD BUTTON AND HOLD JOYSTICK LEFT").
- **Instructions that have to be decoded.** Orders arrive with typos, fading letters or mirrored text, and the caller has to work out what they say before shouting them.
- **Distractions.** Twice a round a hazard interrupts everyone, and from round 3 the text shakes.

### Team

| Person       | Primary responsibility                                                             |
| ------------ | ---------------------------------------------------------------------------------- |
| Jovian Wang  | Individual tasks and their flows, progression through the levels, interface design |
| Elliott Kalt | Game logic, sensors, overall architecture of the hardware integration              |
| Alexa Yang   | Visual interaction design: player feedback, aesthetic experience, UI components    |

All three of us wrote code, playtested and documented. Each prototype combined everyone's input.

### Timeline

| Date           | Goal in the plan                                                                      | What happened                                                                                           |
| -------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Nov 18         | Game mechanics final, components chosen, low-fidelity prototype                       | Mechanics and sensors working on bare Pis early.                                                        |
| Nov 25         | Minimum viable prototype with two physical interfaces and at least one finished level | Game logic complete through all ten rounds. The controller housing was still in design.                 |
| Dec 2          | Final prototype, about 4 playtests outside the group, bugs fixed, report started      | Housing ran about a week late. Game tuning was finished on the day of the final project show, on Dec 7. |
| Final deadline | Report written, working device                                                        | This write-up, two working cubes, and the showcase video in Part 3.                                     |

### Parts

Per cube:

| Part                          | Notes                                                                                                                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Raspberry Pi                  | From the class kit                                                                                                                                                                                           |
| Adafruit Mini PiTFT (135x240) | The screen and the two A/B buttons                                                                                                                                                                           |
| Qwiic sensors                 | Joystick cube: SparkFun Qwiic Joystick and a distance sensor. Touch cube: SparkFun Qwiic Button, Adafruit MPR121 touch sensor and Adafruit I2C rotary encoder. A color sensor is also supported by the code. |
| USB webcam                    | Hand gesture input (open hand or pinch), on the joystick cube                                                                                                                                                |
| Qwiic cables                  | The sensors are chained together                                                                                                                                                                             |
| Copper tape                   | Touch pads on the outside of the touch cube                                                                                                                                                                  |
| USB speaker                   | Sound effects                                                                                                                                                                                                |
| 3 mm black acrylic            | Six laser-cut faces, 126 mm cube                                                                                                                                                                             |
| USB-C power supply            | The cube is powered from the wall                                                                                                                                                                            |

### Fall-back plan

Our fall-back was to drop the game layer and keep a simpler, less stressful cooperative experience, built on the stripped-down version we had already tested. We did not need it, but we moved in that direction: before the showcase we kept the scoring and rounds and made the game much more forgiving (see [Fine-tuning gameplay](#fine-tuning-gameplay)).

### What changed since the initial project plan

- **Laser-cut instead of 3D-printed.** The cube is six flat acrylic faces with finger joints, with one face per input so a face can be recut or swapped on its own.
- **Qwiic sensors and a webcam instead of loose buttons and toggle switches.** The sensors chain on one cable and the code detects them automatically, and the camera adds hand gestures as an input. We did not end up using toggle switches.
- **No extra LEDs.** We initially planned on buying extra LEDs for task feedback, but were able to implement it using a simpler green or red border on the screen plus sound.
- **Easier game.** We made the timing and penalties more forgiving for first-time players before the showcase.

---

## 2. Functioning Project

Two cube controllers, each a self-contained station with three inputs. The joystick cube has the joystick, the camera and the distance sensor. The touch cube has the button, the touch pads and the rotary encoder. Every cube runs the same program and they find each other over MQTT, so there is no server to set up.

| Joystick cube: joystick, camera, distance sensor                            | Touch cube: button, touch pads, encoder                                                                   |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| ![Joystick cube, held, with the screen at top left](imgs/cube-joystick.jpg) | ![Touch cube with copper pads, the knob on top and the screen at the corner](imgs/cube-touch-encoder.jpg) |

### Inputs

Each input has its own face.

| Input           | Cube     | What an order asks for                                       |
| --------------- | -------- | ------------------------------------------------------------ |
| Joystick        | Joystick | Push or hold it up, down, left or right                      |
| Button          | Touch    | Press it one to three times, or hold it                      |
| Touch pads      | Touch    | Touch or hold a numbered copper pad (0 to 4)                 |
| Rotary encoder  | Touch    | Turn the knob 2 to 5 clicks clockwise or counter clockwise   |
| Distance sensor | Joystick | Put a hand close to it, or keep hands away from it           |
| Camera          | Joystick | Show it an open hand, or pinch the thumb against a fingertip |

From round 6 an order can ask for two of a cube's inputs at the same time. On the joystick cube that can mean pinching at the camera while holding the joystick left, or keeping a hand close to the distance sensor while showing the camera an open hand. On the touch cube it means holding the button while holding a pad.

### Feedback

| Channel             | What it tells the player                                                                                                |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Screen, top half    | The order to shout, drawn over a starfield that changes each round                                                      |
| Screen, bottom half | A live readout of this cube's own sensors, so players can see what the cube detects                                     |
| Screen border       | Green for a finished task and red for a mistake or timeout, shown for a second to both the doer and the caller          |
| Title cards         | Launch, the challenge introduced by each round, hazards, and the win or loss                                            |
| Sound               | A speaker inside each cube plays effects for readying up, round start, success, failure, hazards, game over and victory |

### How to play

1. Power on the cubes. Each screen shows the lobby and a grid of that cube's own sensors with their live state.
2. Everyone presses button A on their screen to ready up. The game launches when all players (two or more) are ready.
3. Your screen shows an order for another player's cube, like "TURN ENCODER 3 CLICKS CLOCKWISE", "OPEN HAND AT CAMERA" or "HAND CLOSE TO DISTANCE SENSOR". Shout it. Do what the other players shout at you.
4. A green border means the task was done, a red one means a mistake or a timeout. Both the doer and the caller see it.
5. Survive ten rounds to win. Holding A for 5 seconds ends the game for everyone and returns to the lobby.

### Rules

| Rule               | Value                                                                                                                                                                                                          |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Round length       | 60 seconds, 10 rounds to win                                                                                                                                                                                   |
| Time per task      | 40 s in round 1, 1.5 s less each round (never below 15 s), then halved from round 8. Two-input tasks get 1.5 times as long.                                                                                    |
| Points per task    | 100 minus 4 per second taken, at least 20                                                                                                                                                                      |
| Task times out     | -15 points, counts as an error                                                                                                                                                                                 |
| Wrong button press | -5 points, counts as an error. Touch pads and the other sensors are never penalized.                                                                                                                           |
| Losing             | 10 errors in one round loses the ship                                                                                                                                                                          |
| Hazards            | Twice a round (asteroids, solar flare, ion storm or black hole). After a 2 s warning everyone has 5 s to alternate the A and B buttons six times. +100 if the whole crew makes it, otherwise -50 and an error. |

Each round introduces a new challenge with a title card:

| Round | Challenge  | Effect                                            |
| ----- | ---------- | ------------------------------------------------- |
| 2     | Glitch     | Typos in orders                                   |
| 3     | Turbulence | Shaking text                                      |
| 4     | Nebula     | Fading text                                       |
| 5     | Wormhole   | Mirrored text                                     |
| 6     | Overload   | Some orders need two inputs held at the same time |
| 8     | Warp Speed | Half the time                                     |

The sound effects are CC0 clips from Freesound, credited in [spaceteam/sounds/CREDITS.md](spaceteam/sounds/CREDITS.md).

### How it works

Every cube runs the same program. The cube whose station name comes first alphabetically is elected coordinator: it assigns tasks, judges inputs and keeps the score and timer. If it drops out, another cube takes over.

```mermaid
flowchart LR
    Sensors["Input: joystick / button / touch / encoder / distance / color / camera"]
    Pi["Each Pi: detect devices and interpret sensor readings"]
    Broker["MQTT broker: farlab.infosci.cornell.edu"]
    Coordinator["Elected Pi: assign tasks, judge actions, calculate score and time"]
    Screen["Output: each Mini PiTFT displays another player's task"]
    Buttons["Input: PiTFT A/B buttons"]
    Sensors -->|Qwiic I2C or USB camera| Pi
    Buttons -->|GPIO23 / GPIO24| Pi
    Pi -->|sensor values and button events| Broker
    Broker --> Coordinator
    Coordinator -->|game state| Broker
    Broker --> Screen
```

MQTT topics under `IDD/jovian21/spaceteam/v1` (change the room with `--room`):

- `presence/<station>`: detected controls, ready state and device identity.
- `input/<station>`: sensor readings and PiTFT button events.
- `state`: assigned tasks, timer, score and hazard progress.

<details>
<summary>How to run</summary>

On every Pi, with I2C and SPI enabled, WiFi connected and the sensors plugged in:

```bash
cd "Final Project"
python3 -m venv .venv
source .venv/bin/activate
pip install -r spaceteam/requirements.txt
# Only on a cube with a webcam:
pip install -r spaceteam/requirements-camera.txt
sudo systemctl stop piscreen.service
python spaceteam/game.py
```

Every cube must run the same version of the code. Press PiTFT button A to ready up.

Useful options:

- `--room <name>`: play in a separate room so other groups on the broker do not join your game.
- `--name <name>`: station name, at most 16 characters. The first name alphabetically is the coordinator.
- `--no-camera`: skip the webcam.
- `--min-players <n>`: wait for more than two players.

To test without any hardware, run this in two terminals and type `ready` in each:

```bash
python spaceteam/game.py --headless --name a --simulate button
python spaceteam/game.py --headless --name b --simulate button,touch
```

The simulator then takes commands like `red_button press`, `touch 3`, `a` and `b`.

</details>

---

## 3. Design Process

### Stage 1: bare prototype

The first prototype had the Pis and sensors loose on a table. We used it to prove the networked task loop and to put the game in front of players early ([video of that prototype](imgs/prototype-playtest.mp4)).

![First prototype: Pis and sensors on a table](imgs/prototype-bare-boards.jpg)

The plan from the start was to put each station in a cube. With loose boards on a table, players also had to be shown which input was which.

### Stage 2: the housing

We wanted an encased cube controller that hides the Pi and wiring and leaves only the screen and the inputs on the outside, one kind of input per face.

**Iteration 1: complex chamfered cube on a slotted frame.** A 160 mm cube. Faces pressed onto tabs on an inner frame and chamfer strips rested on the 45 degree edges. Rejected: it was held by friction only and the strips came loose.

![Iteration 1](imgs/iteration-1-chamfered-frame.png)

**Iteration 2: chamfer rails locked with tapered keys.** A 168 mm cube with no glue or hardware. Rails lapped the face edges and a key through two frame tusks locked each rail. Rejected: 38 pieces, too complicated to iterate, cut, and assemble more than once.

![Iteration 2](imgs/iteration-2-keyed-rails.png)

**Iteration 3: initial finger-jointed box.** Six faces that press together, nothing else, following the casing styles we saw for previous years final projects. The Pi with its two USB plugs set the inner size, which gave a 126 mm cube, and we used small fit-test combs to check the joint fit before cutting full faces. The first cut file ([v1](enclosure/spaceteam-cube-126mm-all-parts-v1.svg)) had one fixed set of faces: screen, bottom, speaker, button, encoder and touch.

![Iteration 3: first finger-jointed cut file](imgs/iteration-3-initial-finger-joint.png)

What we changed while revising it (through [v4](enclosure/spaceteam-cube-126mm-all-parts-v4.svg)):

- **Mounting holes removed.** Simplified the openings to focus more on functionality.
- **Screen face.** We were able to shrink the slot for the PiTFT header so that minimal electronics are showing.
- **Touch face.** Twelve engraved squares, each with a small hole, became engraved pad numbers with slots to feed copper tape through.
- **Power.** We landed on an opening for the power cable on an optimal location through the bottom of the controller.

**Final: finger-jointed box with swappable faces.** The final cut file ([v7](enclosure/spaceteam-cube-126mm-all-parts-v7.svg)) keeps the same joints and adds faces for the camera, the distance sensor and the joystick. Each cube is assembled from the faces for the inputs it carries, and faces can be swapped between cubes. The button opening also became a round hole.

![Final interior layout and cut file](imgs/final-layout-and-cut-file.png)

<details>
<summary>Faces in the final cut file</summary>

The file is a 420 x 600 mm sheet for 3 mm material. Red lines are cuts and black lines are engraving. Each face is its own named group:

| Group                    | Opening                                                                 |
| ------------------------ | ----------------------------------------------------------------------- |
| `face_screen`            | 49.5 x 3.5 mm slot for the PiTFT header                                 |
| `face_bottom`            | 13.5 x 8 mm opening for the power cable                                 |
| `face_speaker`           | Grille of 57 holes, 4 mm each                                           |
| `face_button`            | 9 mm hole                                                               |
| `face_encoder`           | 18.4 mm square opening                                                  |
| `face_touch`             | Engraved pad numbers, with two 7 x 1.5 mm slots per pad for copper tape |
| `face_joystick_*`        | 28 mm opening (two variants, `encoder-type` and `touch-type`)           |
| `face_distance_*`        | 10 mm opening (same two variants)                                       |
| `face_camera`            | 69.6 x 19.6 mm opening for the webcam                                   |
| `coupon1a` to `coupon3b` | Fit-test combs, marked with one to three dots                           |

</details>

**Assembly.** We tested all the electronics outside the box first, then fitted them in the MakerLAB.

| Electronics before the housing                                | Fitting them into the cubes                     |
| ------------------------------------------------------------- | ----------------------------------------------- |
| ![Pi, speaker and Qwiic sensors laid out](imgs/internals.jpg) | ![Two cubes during assembly](imgs/assembly.jpg) |

How a cube goes together:

1. **Cut.** Laser cut the fit-test combs from the same 3 mm sheet first and press them together to check the joints on your cutter. Then cut six faces per cube: screen, bottom, speaker and one face for each input the cube will carry.
2. **Mount the inputs.** Fix each sensor behind its opening. For the touch face, stick a copper tape pad next to each engraved number, feed it through the slots and connect it to the matching MPR121 input (pad 0 to input 0, and so on).
3. **Wire.** Chain the sensors with Qwiic cables to the Pi. The Mini PiTFT sits on the outside of the screen face with its header passing through the slot to the Pi's GPIO pins. Plug the speaker into USB and place it behind the grille. On the joystick cube, plug the webcam into USB and seat it in the camera opening.
4. **Close.** Press the faces together, with the power cable through the bottom opening.
5. **Install and run** the software on each Pi (see "How to run" at the end of [Part 2](#2-functioning-project)).

Design Process Photos/Videos

https://drive.google.com/file/d/1pSL-ym0P19_ijmEnVsgtF74bN7Vu52nt/view?usp=sharing

<img width="429" height="572" alt="Screenshot 2026-12-12 at 4 57 56 PM" src="https://github.com/user-attachments/assets/c641ca91-0e69-4eed-b908-0070045a8cf0" />

<img width="429" height="576" alt="image" src="https://github.com/user-attachments/assets/3bc28067-83b9-48a3-8444-edcd148e9172" />

### Testing

[![Click to download video](imgs/playtest-preview.jpg)](imgs/playtest.mp4)

Classmates playing on the finished cubes ([imgs/playtest.mp4](imgs/playtest.mp4))

https://drive.google.com/file/d/1CM_lzLpqTXgfpDbZu5Ud94fn4IDrGN2w/view?usp=sharing

https://drive.google.com/file/d/1H77h8RaNLtntHQFDPIpOlstv5QJNzNZ0/view?usp=sharing

https://drive.google.com/file/d/1mIxaNC0WV6q6nEjtDFkQH-tz1bt41L21/view?usp=sharing

### Feedback from testing

People outside the team played the game, including Constance, Hannibal, Teresa, Stacey, Rohit, Wendy, Fanning, and Chloe. What they told us and what we changed:

- Players needed to be told what each input was. We added the grid of live sensor states under the instruction so they can see what the cube detects.
- Players expected the joystick to be a quick flick and the camera to recognize gestures at once, and both needed holding longer than they expected. Held inputs need to be stable for 0.35 seconds and never cost points.
- Everyone pinches differently, so "pinch" became the thumb touching any fingertip, against an open palm.
- Learning the game for the first time was more difficult than expected, so the game needed to start much easier than initially set.
- Joystick direction was vague, since the cube can be held in different orientations.
- Buttons and touchpads were constantly mixed up on the final controller.

### Fine-tuning gameplay

Holding the controller changed which mistakes were fair, and as mentioned before, first-time players needed more room. After the final controllers were completed and feedback was collected, we fine tuned the game:

| Change                   | Before                      | After                                                                              |
| ------------------------ | --------------------------- | ---------------------------------------------------------------------------------- |
| Touch pads               | Wrong pad cost 5 points     | Free, because on the encased controller the pads are too easy to brush by accident |
| Time per task            | 20 s, shrinking to 7.5 s    | 40 s, shrinking to 15 s                                                            |
| Errors allowed per round | 5                           | 10                                                                                 |
| Speed bonus              | Loses 8 points per second   | Loses 4 points per second                                                          |
| Hazard window            | 1.5 s warning, 2 s to react | 2 s warning, 5 s to react                                                          |
| Hazard prompt            | "A / B"                     | "MASH THE 2 BUTTONS BELOW!"                                                        |

In the future, we would also engrave the orientation of the joystick onto the casing to prevent confusion, as well as the name of each input on the corresponding sides to prevent mix-ups.

### What we learned

- **Sensors need checking against real hands.** Sampling the joystick's center at startup made some directions impossible, touch pads get brushed by accident, hand orientations required a certain distance from the camera for proper recognition.
- **Live feedback to show players what the device sees.** The live sensor feedback did more for first-time players than any instruction text.
- **The form changes the game.** With the inputs on different faces, players turn the cube to find them, and accidental touches became common enough that we stopped penalizing them to keep the game fun.

---

## 4. Code and Design Files

```
Final Project/
├── README.md
├── spaceteam/                  game code, runs on every Pi
│   ├── game.py                 MQTT, coordinator election, sounds, display loop
│   ├── engine.py               game rules: tasks, scoring, rounds, hazards
│   ├── hardware.py             sensor discovery and readings, PiTFT display and buttons
│   ├── visuals.py              draws the screen
│   ├── requirements.txt        base game, all I2C sensors, Mini PiTFT
│   ├── requirements-camera.txt only for a cube with a webcam
│   └── sounds/                 sound effects and credits
├── enclosure/                  laser cut files (v7 is the final one)
└── imgs/                       photos, design images, video
```
