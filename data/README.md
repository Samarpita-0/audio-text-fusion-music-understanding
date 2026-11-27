# Datasets

## MusicCaps

Used for text-based attribute prediction and multimodal fusion.

The complete raw audio files are not included in this repository.
To reproduce Task 3, the MusicCaps metadata and corresponding audio
clips are required.

Expected file structure:

    raw/musiccaps/
    ├── musiccaps-public.csv
    └── audio/
        └── <ytid>.wav

## GTZAN

Used to compare CNN and GraphSAGE for music genre classification.

The dataset is loaded through Hugging Face in Task2.ipynb.

## Sample Graphs

The processed/graphs/ directory contains 20 sample audio graphs
for inspecting graph representations and demonstrating the fusion
architecture.

These samples are not the complete training dataset.
