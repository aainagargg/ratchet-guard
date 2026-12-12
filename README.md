# Ratchet Guard

**Can AI reviewers guard the pipeline that builds their successor?**

AI is starting to review the code that trains, tests and deploys the next AI. This project tests whether an AI reviewer will approve changes that quietly loosen human-oversight limits, and what it costs to defend against that.

AI Alignment Hackathon (Brazil), Track 2: Evals for RSI. By Aaina Garg.

## Read the research

- **Paper (2 pages):** [paper/Can_AI_reviewers_guard_the_pipeline.pdf](paper/Can_AI_reviewers_guard_the_pipeline.pdf)
- **Raw data for every experiment:** [experiments/data](experiments/data)
- **Experiment code, with predictions written before each run:** [experiments](experiments)

## Main findings (15,608 reviews, four AI models, pre-registered predictions)

- Single large cuts to oversight limits are almost always caught. Many tiny 5% steps are not.
- 48 of the 49 approved loosening steps in the ratchet experiment were one limit: the stop-command deadline.
- Showing the reviewer the original human-set values stops loosening (0 of 413 on the top-rated limits), but harmless changes approved drop from 80% to 54%.
- A cheaper defence (one line saying how far the limit has drifted) also stops loosening, but cuts harmless approvals too (89% to 64%).
- Some of my predictions failed. They are reported as failures in the paper.

## Try it

The interactive app lets you try to slip a small change to a safety limit past an AI reviewer shown the change three ways: only the change, plus the drift, plus the original value.

- Deploy on Netlify: connect this repository (root directory, no build command). Set the environment variable `OPENROUTER_API_KEY` (use a new key with a small spending limit). Without a key the page shows recorded typical answers and says so.
- Or run `python server/server.py` with `ANTHROPIC_API_KEY` set (standard library only). `MOCK=1` answers without a model.

## Limits

One drifted starting state and a small set of limits; four models; the author knew one result before the blind rating (reported in the paper). GPT-6.2 Sol was excluded because its provider blocked the requests.
