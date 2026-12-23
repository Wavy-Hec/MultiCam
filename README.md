# MultiCam

If several cameras are watching the same scene and you ask a vision-language model a question about it, what's the best way to show it the video? You can give it all the views at once, or have it look at each camera separately and then reason over the notes. This repo tests both, plus a few ways of picking only the frames that matter. It's the code behind my master's thesis.

The models are Qwen3-VL-8B (Thinking and Instruct), Qwen2.5-VL-7B, Qwen3.8-27B and InternVL3-8B.

## What gets compared

| Setup | What the model sees |
|---|---|
| Native | Every view or clip, one after another |
| Centralized | All the views tiled into one labeled image |
| Decentralized | One view at a time. It describes each one, then answers from the descriptions |
| Selection | Only the clips or frames that look relevant to the question |
| Blind | No video at all, to see how far the question text gets it |
| Single view | One camera at a time, to find the best view for each question |

Selection has a few versions. Some pick whole clips by CLIP or SigLIP score, some rank individual frames, some use the answer options or search phrases the model writes, and one cuts each clip into segments and keeps the best ones. Frames always stay in time order. There are also controls that spend the same frame budget without looking at the question.

Each setup runs several times so every accuracy comes with a spread, and the models' reasoning is saved so you can see why an answer went wrong.

## Benchmarks

- [All-Angles-Bench](https://github.com/Chenyu-Wang567/All-Angles-Bench): photos of one scene from several cameras, with questions about counting, direction, camera pose and matching things across views.
- [MVU-Eval](https://github.com/NJU-LINK/MVU-Eval): up to thirteen videos per question, including driving and sports filmed from several angles.
- CrossView / MEVA: surveillance video from synchronized cameras.
- [CVBench](https://huggingface.co/datasets/Dongyh35/CVBench): questions across two to four separate videos. I don't have its clips, so it only runs blind.

## Running it

There are two conda environments: `cvbench` for the Qwen models and the analysis, and `internvl` for
InternVL3, which needs an older version of transformers. Benchmark data lives under
`data/` (untracked); question subsets are JSONs under `analysis/`, produced by
the converter scripts there (`convert_allangles.py`, `convert_mvueval.py`,
`convert_crossview.py`, `convert_cvbench.py`). See `analysis/README.md` for which
JSON is which and what every script there does.

All-Angles-Bench downloads from its HF release; its Ego-Exo4D scenes additionally
require accepting the Ego-Exo4D license. MVU-Eval downloads from its HF release.
CrossView/MEVA setup is described in `hosting/README.md`.

Runs go through `bench/run_bench.sbatch`, which calls `python -m bench.run_bench`. It splits the work
across a SLURM array and can pick up where it stopped:

```bash
# All-Angles-Bench, all three arms:
SUBSET=analysis/allangles_dev_subset.json VIDEO_ROOT=data/allangles \
  METHODS=cvbench_native,centralized,per_stream MONTAGE_KIND=view STREAM_KIND=view \
  CELL_PX=1024 sbatch bench/run_bench.sbatch

# MVU-Eval, decentralized arm, InternVL3:
ENV=internvl SUBSET=analysis/mvueval_dev_subset.json VIDEO_ROOT=data/mvueval \
  METHODS=per_stream STREAM_KIND=video BACKENDS=internvl3 \
  sbatch bench/run_bench.sbatch

# MVU-Eval, segment selection at a fixed total frame budget, InternVL3:
ENV=internvl SUBSET=analysis/mvueval_qa.json VIDEO_ROOT=data/mvueval \
  METHODS=segment_select_siglip BACKENDS=internvl3 BUDGET=32 DEDUP_TAU=1 \
  sbatch bench/run_bench.sbatch
```

For photos, raise `CELL_PX`: the centralized arm resizes every view into a
`CELL_PX` square montage cell, so the default gives it far fewer visual tokens per
view than the native arm, which sees the images at source resolution. A larger cell
narrows that gap but doesn't close it, so compare the recorded `input_tokens` before you
credit a difference to the setup itself.

See the header of `bench/run_bench.sbatch` and `python -m bench.run_bench --help`
for all the options.

Scoring and figures: `python -m bench.plots` builds the summary table and plots
from result JSONLs (one benchmark per call); `python -m bench.chance_level`
prints a subset's random-guessing floor; `analysis/allangles_consistency.py`
reports paired-question consistency for All-Angles-Bench. Results land in
`bench/results/` (untracked). Per-question records and the run registry come
from `python3 analysis/export_question_records.py`; `analysis/README.md`
indexes the rest.

## Data and licenses

- All-Angles-Bench ([paper](https://arxiv.org/abs/2504.15280)): MIT metadata. The Ego-Exo4D images have their own license and aren't included here.
- MVU-Eval ([paper](https://arxiv.org/abs/2511.07250), [data](https://huggingface.co/datasets/MVU-Eval-Team/MVU-Eval-Data)): Apache-2.0.
- CrossView: UT Austin's multi-camera dataset. The MEVA videos are CC-BY-4.0.
- CVBench ([paper](https://arxiv.org/abs/2508.19542), [data](https://huggingface.co/datasets/Dongyh35/CVBench)): CC-BY-4.0. The question file is in `analysis/`, the clips aren't.

`Video-R1/` is a copy of [tulerfeng/Video-R1](https://github.com/tulerfeng/Video-R1), thanks to its authors. Everything in `bench/` and `analysis/` is this project's own work.

This started as a harness for CVBench, and that early version is at commit `27c96b1`. The team's shared version is at [adihebbalae/multicam-harness](https://github.com/adihebbalae/multicam-harness).
