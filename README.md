# surgical-peg-transfer-arm

# Vision-guided peg transfer with a low-cost robot arm

Teaching an SO-ARM101 to perform the laparoscopic peg-transfer
task autonomously, from camera input alone.

## Goal

Move rings between pegs on a surgical skills board without
teleoperation, and report a measured success rate over 40 trials.

## Approach

1. Teleoperate the arm and record demonstrations (LeRobot)
2. Train an ACT policy on those demonstrations
3. Locate pegs with OpenCV and score each run on success and time

## Hardware

- SO-ARM101 Pro (leader + follower), Seeed Studio
- USB camera, fixed top-down mount
- 3-Dmed SBT2 peg-transfer board

## Task specification

The task is a single-arm peg transfer, adapted from the Fundamentals of
Laparoscopic Surgery peg-transfer drill. This spec is fixed before the first
demonstration is recorded. Any change to it invalidates comparison with earlier
runs, so changes are dated below rather than edited in place.

### Objects

| Property | Value |
|---|---|
| Ring outer diameter | TBD mm |
| Ring inner diameter | TBD mm |
| Ring material | Silicone O-ring |
| Ring colour | TBD — chosen for HSV separation from the board and the bench |
| Rings per run | 3 |

### Board

| Property | Value |
|---|---|
| Board | 3-Dmed "Pea on a Peg #2" (SBT2), 5 × 5 in base |
| Peg height | TBD mm |
| Peg spacing, centre to centre | TBD mm |
| Pegs used | 3, numbered left to right from the arm's base |
| Start peg | Peg 1 |
| Goal peg | Peg 3 |
| Board position | Fixed relative to the arm base; outline marked on the bench in tape |

### Arm

| Property | Value |
|---|---|
| Robot | SO-ARM101 follower, 6 DOF |
| Home pose | TBD — six joint angles, recorded once and reused for every episode |
| Camera | Fixed top-down, position marked in tape, never moved between sessions |
| Camera resolution and rate | TBD |

Every episode begins and ends at the home pose. The arm is returned to home
before the ring is reset.

### Success

A run counts as a success when all of the following hold:

1. The ring is fully seated on the goal peg — resting on the board, not hung
   partway down the shaft.
2. It is still seated three seconds after the arm returns to home.
3. The whole transfer completed within **TBD seconds** of the episode starting.
4. The arm did not collide with the board or knock over a peg.

Seating is judged by the vision layer, not by eye: the ring's detected centroid
must lie within TBD px of the goal peg's centroid, on the frame captured three
seconds after the arm reaches home.

### Failure modes

Every failed run is logged under exactly one of these. The first one that occurs
is the one recorded.

| Code | Meaning |
|---|---|
| `miss` | Gripper closed without the ring, or failed to lift it clear of the start peg |
| `drop` | Ring was lifted clear, then released before reaching the goal peg |
| `wrong_peg` | Ring was seated, but not on the goal peg |
| `unseated` | Ring reached the goal peg but did not stay seated for three seconds |
| `collision` | Arm struck the board or displaced a peg |
| `timeout` | Episode exceeded the time limit with the ring still in transit |

### Logging

One CSV row per run: timestamp, run index, outcome (`success` or a failure code),
completion time in seconds, policy checkpoint used, and a free-text note.
Results are reported as a success rate over 40 consecutive trials, with the
failure breakdown alongside — never the success rate alone.

### Changes

| Date | What changed and why |
|---|---|
| | |


## Status

Started December 2026. Results and failure analysis below as they land.

## Results

_Pending._
