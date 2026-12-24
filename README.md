# SmolVLA: does the robot really listen?

I spent most of this project understanding how a robot can go from a sentence to a movement. This page explains what I understood, then the small experiment I built to check it.

## From VLM to VLA

A **VLM** (Vision-Language Model) takes an image and a text, and answers with text. The image is cut into patches, and an encoder turns them into tokens. Words also become tokens. Once everything is a token, one Transformer can read the image and the sentence together. Show it a table and it can say "there is a soup can next to the milk", but it cannot move anything.

A **VLA** (Vision-Language-Action model) starts from a VLM and changes the output: it answers with movements instead of words.

| | Input | Output |
|---|---|---|
| VLM | image + text | text |
| VLA | image + text + state of the robot | actions |

## How SmolVLA produces a movement

1. **It reads the scene.** Two camera images, the instruction and the state of the arm (8 numbers) all become tokens.
2. **The VLM part (SmolVLM2)** puts them together: what is on the table, and what is asked.
3. **The action expert** starts from 50 random actions and cleans them step by step, while looking at what the VLM understood. This is called flow matching.
4. **The arm moves.** Each action is 7 numbers: 3 for the position, 3 for the rotation, 1 for the gripper.

Older models such as RT-2 write each action as if it were a word, one token after another. SmolVLA produces a whole block of continuous movements at once.

## The question

The model receives the image and the sentence together. So when it succeeds, how do I know it used the sentence? It could just recognise the scene and repeat the movement it learned.

To check, I kept the same scene and changed only the sentence. The simulation runs with LeRobot, MuJoCo and LIBERO.

| Instruction | Soup in the basket |
|---|---|
| Original: pick up the alphabet soup | 2/3 |
| Empty | 0/3 |
| Changed: pick up the milk | 2/3 |
| Original, in Turkish | 0/3 |

**[Watch the 12 videos](https://drive.google.com/drive/folders/1GAwAKW50OUa7H6CMghI9hhYM-3WzR_TL?usp=sharing)**: `eval_obj0` (original), `experience/B_vide` (empty), `experience/C_echangee` (milk), `experience/D_turc` (Turkish).

When I asked for the milk, the robot still took the soup. Without any sentence it failed. My reading: it needs a sentence that looks like the ones it was trained on, but it follows the scene it knows more than the object I name.

## Limits

- 3 trials per instruction and only one task.
- Simulation only. I used a model already trained on LIBERO.

## Where I want to go

- Build a small autonomous car that follows instructions in natural language. In the first version, an LLM will turn the sentence into simple commands. Later I want to add a camera and get closer to a real VLA.
- Train SmolVLA on a real SO-101 arm with my own demonstrations, and run the same test again.

The tests ran on Google Colab (T4 GPU).

## References

- SmolVLA: Shukor et al. (2025), https://arxiv.org/abs/2506.01844
- RT-2: Brohan et al. (2023), https://arxiv.org/abs/2307.15818
