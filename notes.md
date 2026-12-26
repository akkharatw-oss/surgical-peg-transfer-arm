# Notes — LeRobot + SO-ARM101

Day 3 reading notes. Written before the hardware arrived, from the LeRobot docs
(v0.7.x and the main branch, which differ in places). Anything marked **VERIFY**
I could not confirm from the docs and need to check against the real arm.

Sources:
- https://huggingface.co/docs/lerobot/so101
- https://huggingface.co/docs/lerobot/main/en/getting_started_real_world_robot
- https://huggingface.co/docs/lerobot/act
- https://huggingface.co/docs/lerobot/lerobot-dataset-v3

---

## 1. The three setup commands

These run once, in this order, before anything else works. All three talk to the
servo bus over USB, not to a simulator.

### `lerobot-find-port`

Tells you which serial port an arm is on.

```
lerobot-find-port
```

It lists the candidate ports, asks you to **unplug the arm's USB cable**, then
reports which port disappeared — that one is the arm. Plug it back in.

Output looks like `/dev/tty.usbmodem575E0032081` on macOS, `/dev/ttyACM1` on
Linux. Writes nothing to the motors or to any config file; it only prints the
port, which you then paste into every later command.

Run it twice — once for the leader, once for the follower — and write both ports
down. On Linux you may need `sudo chmod 666 /dev/ttyACM0`.

**VERIFY:** whether the port name survives a reboot or a replug on my Mac. If it
changes, every stored command string is wrong and this gets re-run first.

### `lerobot-setup-motors`

Gives every servo its own ID on the shared bus.

```
lerobot-setup-motors \
    --robot.type=so101_follower \
    --robot.port=/dev/tty.usbmodem585A0076841
```

and for the leader:

```
lerobot-setup-motors \
    --teleop.type=so101_leader \
    --teleop.port=/dev/tty.usbmodem575E0031751
```

The important physical detail: **one motor at a time, not daisy-chained.** Plug
in a single motor, press Enter, the script writes that motor's ID and the bus
baudrate into its non-volatile EEPROM (`'gripper' motor id set to 6`), then you
move to the next one. Start with the gripper. Only after all six are done do you
chain them with the 3-pin cables, with shoulder_pan (id 1) nearest the board.

Joint → ID map for the SO-101:

| ID | Joint |
|----|-------|
| 1 | shoulder_pan |
| 2 | shoulder_lift |
| 3 | elbow_flex |
| 4 | wrist_flex |
| 5 | wrist_roll |
| 6 | gripper |

Because the IDs live in EEPROM, this survives power-off. It should only ever need
doing once per arm — unless a motor gets swapped.

Python equivalent: `follower.setup_motors()` / `leader.setup_motors()`.

### `lerobot-calibrate`

Learns the physical range of every joint so that raw encoder counts become
meaningful, comparable positions.

```
lerobot-calibrate \
    --robot.type=so101_follower \
    --robot.port=/dev/tty.usbmodem58760431551 \
    --robot.id=my_awesome_follower_arm
```

Physically: put every joint near the middle of its travel, press Enter, then move
each joint through its **full** range.

Why it matters, and this is the part worth actually understanding: calibration is
what makes the leader and the follower report the *same numbers in the same
physical pose*. Without it, a demonstration recorded on the leader describes a
pose the follower would reach differently, and the dataset is quietly wrong.
It is also what lets a policy trained on one SO-101 run on a different one.

The `--robot.id` / `--teleop.id` names identify each arm, so pick names now and
never change them — they appear in every later command.

**VERIFY:** where the calibration file is written and in what format. The docs
don't say. Find it, and commit a copy to the repo, because losing it means
re-doing this and possibly invalidating the dataset.

---

## 2. What a dataset episode contains

An episode is one complete demonstration — one pick-and-place, start to finish.
A dataset is many episodes. Per frame, recorded at the camera's fps:

| Key | dtype | Shape | What it is |
|-----|-------|-------|------------|
| `observation.state` | float32 | [6] | Where the arm **is** — the six joint positions, this instant |
| `action` | float32 | [6] | Where it was **told to go** — the six commanded positions |
| `observation.images.<cam>` | video | [480, 640, 3] | One frame per camera, stored in mp4, not in the table |
| `timestamp` | float32 | [1] | Seconds since the episode started |
| `frame_index` | int64 | [1] | Index within this episode |
| `episode_index` | int64 | [1] | Which episode |
| `index` | int64 | [1] | Global index across the whole dataset |
| `task_index` | int64 | [1] | Points at a task string in `meta/tasks` |

The last five are added by LeRobot automatically. The task string ("Move the ring
to the far peg") is stored once in the metadata, not repeated per frame.

**The thing to actually internalise:** state and action are *both* joint
positions, one frame apart in intent. During teleoperation the action is where
the leader arm is, and the state is where the follower got to. The policy learns
to produce the action given the image and the state. There is no reward and no
label beyond that — it is pure imitation.

### On disk (v3.0)

```
dataset/
├── meta/
│   ├── info.json       # the schema: every feature, its dtype and shape, fps, path templates
│   ├── stats.json      # mean/std per feature, used to normalise during training
│   ├── tasks.parquet   # task_index → task string
│   └── episodes/       # per-episode records: length, task, offsets into the shared files
├── data/
│   └── chunk-000/file-000.parquet    # the numeric columns, many episodes per file
└── videos/
    └── observation.images.front/chunk-000/file-000.mp4
```

v3.0 packs many episodes into few large files and uses offsets in the metadata to
find each one. v2.1 wrote one parquet and one mp4 per episode. Same idea, so if
tutorials look different from my directory, that's why — check `info.json` first,
it's the only file that has to be read to know the layout.

So one frame is split across three places: numbers in `data/`, image in
`videos/`, task string in `meta/`. There is no single record holding all of it.

### Recording

```
python -m lerobot.record \
    --robot.type=so101_follower --robot.port=<follower port> --robot.id=<follower name> \
    --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 1920, height: 1080, fps: 30}}" \
    --teleop.type=so101_leader --teleop.port=<leader port> --teleop.id=<leader name> \
    --display_data=true \
    --dataset.repo_id=${HF_USER}/peg-transfer \
    --dataset.num_episodes=30 \
    --dataset.single_task="Move the ring from the near peg to the far peg"
```

fps is set on the **camera**, not on the recording. Defaults worth knowing:
`num_episodes` 50, `episode_time_s` 60, `reset_time_s` 60 (the gap where you put
the ring back). `--dataset.push_to_hub=False` keeps it local.

---

## 3. What ACT takes and returns

ACT = **Action Chunking with Transformers**, from Zhao et al., *Learning
Fine-Grained Bimanual Manipulation with Low-Cost Hardware* (2023).

**In**, for a single timestep:
- one RGB frame per camera
- `observation.state` — the six current joint positions
- a latent style variable `z` from a CVAE, learned during training and **set to
  zero at inference**

**Out:** not one action. A **chunk** of `k` future actions — a `k × 6` matrix of
joint targets covering the next ~k timesteps, produced in a single forward pass.

Architecture: ResNet-18 per camera for vision → transformer encoder that fuses
image features, joint positions and `z` → transformer decoder that emits the
whole action sequence with cross-attention.

Config values that matter:

| Param | Default | Meaning |
|-------|---------|---------|
| `n_obs_steps` | 1 | Observation frames fed in. Must be 1 |
| `chunk_size` | 100 | Actions predicted per forward pass |
| `n_action_steps` | 100 | Actions actually executed before re-querying (≤ chunk_size) |

Two consequences worth remembering:

**ACT has no memory.** `n_obs_steps = 1` means every decision is made from what
it sees *now* plus where the joints are *now*. It cannot know it already tried
and failed to grab the ring. If the task needs history, ACT is the wrong tool.

**Chunking is the defence against compounding error.** Predicting one step at a
time lets small errors accumulate until the arm is somewhere the training data
never covered. Emitting 100 coherent steps at once avoids that, but the fewer
steps you execute before re-querying (`n_action_steps`), the more often it
re-checks reality — at the cost of smoothness. If my arm is smooth but drifts
away from disturbances, that's the knob.

Training:

```
python lerobot/scripts/train.py \
  --dataset.repo_id=${HF_USER}/peg-transfer \
  --policy.type=act \
  --output_dir=outputs/train/act_peg \
  --job_name=act_peg \
  --policy.device=cuda \
  --wandb.enable=true
```

Start at batch size 8 and raise it if the GPU allows. Resume with
`--config_path=outputs/train/.../train_config.json --resume=true`.

Evaluation is `lerobot.record` again, with `--policy.path` pointing at the
trained model, and the dataset name **must start with `eval`**.

---

## 4. Five things likely to break

### 1. The serial port moves
Ports get renamed on reboot, on replug, or if the two arms enumerate in a
different order. Symptom: a command that worked yesterday fails with a port
error, or worse, connects to the *wrong arm*.
**Check first:** re-run `lerobot-find-port` for both arms before blaming
anything else. On Linux, `ls -l /dev/ttyACM*` and the chmod. Never hard-code a
port into a script without a comment saying it may change.

### 2. Motor IDs set wrong
Setting IDs with motors daisy-chained, or in the wrong order, gives two motors
the same ID or maps a joint to the wrong index. Symptom: commanding the elbow
moves the wrist, or one motor doesn't respond at all.
**Check first:** does each joint move individually and correctly, one at a time,
against the ID table above? If not, redo `lerobot-setup-motors` with a single
motor connected. Do not try to fix this later in software.

### 3. Calibration drifts or doesn't match
If leader and follower are calibrated differently — or a servo horn slips, or I
recalibrate halfway through a dataset — recorded actions stop corresponding to
real poses. Symptom is nasty because it's silent: training runs fine, loss goes
down, the policy does nothing sensible on the arm.
**Check first:** hold leader and follower in visibly the same pose and compare
reported joint values. If they disagree, recalibrate **both** and treat any data
recorded before that as suspect. Never recalibrate mid-dataset.

### 4. The camera moves, or isn't the camera I think it is
`index_or_path: 0` is not a stable identity — plugging in another USB camera, or
the laptop's built-in one waking up, reorders them. And physically nudging the
camera between recording sessions is the classic way these datasets quietly go
bad: the policy learnt pixel positions, and they all just shifted.
**Check first:** `--display_data=true` and actually look at the feed before
recording. Clamp the camera and mark its position with tape. Record each batch of
demonstrations in one sitting under the same lighting.

### 5. Training config errors
The docs' example says `--policy.device=cuda`. My Mac has no CUDA — that's `mps`
locally or a cloud GPU. Expect the first training run to fail on a config
mismatch rather than anything deep: wrong `repo_id`, batch size over GPU memory,
an eval dataset not named `eval*`.
**Check first:** read the traceback's last line before changing anything. Config
errors name the offending key. Also confirm `meta/info.json` lists the features
and shapes I expect — if `observation.state` isn't `[6]`, the problem is upstream
in recording, not in training.

---

## Open questions to answer once the arm is here

- Where does `lerobot-calibrate` write its file, and what's in it?
- What fps do I actually get at 1920×1080, and should I drop to 640×480 for a
  higher, steadier rate?
- How long is one peg-transfer episode in seconds? That sets `episode_time_s`.
- Is 6-dim `observation.state` in radians, degrees, or normalised units?

### Confirmed: #5, training config errors

Pipeline smoke test, Dec 26, before any hardware arrived. Trained ACT on
`lerobot/svla_so101_pickplace` (50 episodes, 11,939 frames, 30 fps) on a Colab
T4, 2,000 steps, batch size 8. Three startup failures before it ran:

1. `ImportError: 'av' is required` — a bare `pip install lerobot` has no video
   decoder, and datasets store camera frames as mp4. Fix: `lerobot[dataset]`.
   This affects the local install too, which was `lerobot[feetech]` only.
2. `ValueError: 'repo_id' argument missing` — pushing to the Hub is on by
   default. Fix: `--policy.push_to_hub=false`.
3. `ImportError: trackio` — experiment tracking is on by default and not
   installed. Fix: `--trackio.enable=false`.

Working command is in the Colab notebook. Model is 51,597,190 parameters,
ResNet-18 vision backbone, `use_vae: True` — the CVAE and the ResNet from the
ACT paper, confirmed in the defaults.

The training path works. In January, a training failure means the data, not
the setup.
