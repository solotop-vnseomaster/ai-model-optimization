# FLUX.1 on an 8 GB GPU: 22% smaller, 12% less time per step

FLUX.1 [dev] at Q4_K_S does not fit in the VRAM that ComfyUI could use on my RTX 4060 8 GB. About 1.2 GB spills into system RAM. I reduced the model from **6.81 GB to 5.28 GB**, so it loads completely.

In a blind test of 30 image pairs, I found no evidence that the smaller version looks worse.

![Same prompts and seed across three versions](assets/flux-dev-comparison.jpg)

## Results: FLUX.1 [dev]

1024×1024, 28 steps, guidance 3.5.

| | Q4_K_S | Optimized |
|---|---|---|
| Model size | 6.81 GB | **5.28 GB** |
| Fits in available VRAM | No, 1.2 GB offloaded | **Yes** |
| Time per step, average of 4 images | 4.05 s | **3.56 s** |

**Blind test.** I compared 30 pairs with the same prompt and seed, without knowing which version was which. The rule for calling the optimized version worse was written before judging.

| Preferred | Pairs |
|---|---|
| Optimized version | 10 |
| Q4_K_S | 11 |
| No preference | 9 |

I marked no image as broken in either version. This is a small test with one judge, so it does not prove that the two are equal. Images also differ in small details, such as background objects.

## Results: FLUX.1 [schnell]

24 images per version, 4 steps. Four prompts with people or animals, 6 seeds each. The images were shuffled and the version names hidden. An AI assistant, not a person, counted those with severe errors such as extra limbs.

| | Size | Median time per image | Images with severe errors |
|---|---|---|---|
| Q8_0 | 12.7 GB | 21.4 s | 5 of 24 |
| Q4_K_S | 6.78 GB | 19.6 s | 7 of 24 |
| Optimized, safer setting | 5.52 GB | 18.3 s | 7 of 24 |
| Optimized, smaller setting | 5.25 GB | 17.8 s | 8 of 24 |

These differences in error counts are too small to rank the versions. In an earlier 12-prompt check, the smaller setting drew a two-headed fox once. It did not happen again in six more seeds, but I use the safer setting for [schnell] because it still fits in VRAM.

## The bug that images did not show

An early version produced good-looking images, but it was wrong. I had added a check that runs during generation and compares the model's behavior with what I had calculated. It read 5.9 where I expected 2.3. The cause was a tiny rounding difference in one setting, which the model then amplified. After the fix, the check read 4.58 against a newly calculated 4.39.

Looking at the images would not have found this.

## Limits

- Tested on one PC: RTX 4060 8 GB, 32 GB RAM, Windows, ComfyUI with ComfyUI-GGUF.
- The [dev] version only supports guidance values from 2.0 to 5.0 in steps of 0.1.
- The optimized [dev] model was tested with one character LoRA: 4 image pairs, same prompt and seed. The character stayed consistent and small background details differed. An internal check showed a larger approximation error than in earlier tests without a LoRA, so other LoRAs need their own test. The [schnell] version has not been tested with LoRAs.
- I compared against Q4_K_S and Q8_0, not the full-precision model.

## What is not described here

This page covers the results and how they were checked, not how the model was modified. Clients receive those details for their own project. I do not claim that the underlying ideas are new. Others have published related techniques, and I can send references on request.

## License

FLUX.1 [dev] is released under a non-commercial license. The [dev] work here is a technical study. I do not sell or distribute those weights. For commercial work I use models whose license allows it, such as [FLUX.1 [schnell]](https://huggingface.co/black-forest-labs/FLUX.1-schnell) (Apache 2.0), or a model you have licensed.

## How this was made

AI did most of this work, automated through a skill I built myself: a structured workflow that researches a problem, designs a solution, writes the code and tests it. My main role is review. I decide what gets built and check the results before they are published. For this project, I also judged the 30 blind image pairs myself.

## Have a hard problem?

This project is a demonstration of how I work, not a product. I use AI to work through difficult technical problems, and yours does not have to be about AI models. Send me a short description, what you have tried, and the result you need: **phanthanhgiang83@gmail.com**

I work in writing, by email or chat.
