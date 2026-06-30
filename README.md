# Ghost Composer: Symbolic Music Generation

A generative AI music project that creates symbolic piano compositions from MIDI data using probabilistic sequence modeling.

## Overview

Ghost Composer is a symbolic music generation project focused on generating piano music from expressive MIDI performances. The project explored how musical structure can be represented as note events and how probabilistic sequence models can generate new musical ideas.

The system supports both unconditioned music generation and melody-conditioned accompaniment generation.

## Motivation

Music generation is a challenging sequence modeling problem because generated outputs need to preserve timing, pitch structure, repetition, harmony, and musical coherence.

This project was designed to explore:

- How MIDI performances can be converted into structured note-event data
- How probabilistic sequence models can learn musical patterns
- How generated music can be evaluated using musical and statistical features
- How conditioning on a melody can guide accompaniment generation

## Dataset

The project used expressive piano MIDI performances from a large symbolic music dataset.

Raw MIDI data is not included in this repository due to size and licensing considerations. See `data/README.md` for setup notes.

## Approach

The pipeline included:

- MIDI loading and preprocessing
- Conversion of performances into note-level tables
- Extraction of pitch, timing, duration, velocity, and interval features
- Dataset exploration and musical fingerprinting
- Random and Markov baseline generation
- Probabilistic sequence modeling
- Unconditioned music generation
- Melody-conditioned accompaniment generation
- MIDI export for generated compositions

## Generation Tasks

### Unconditioned Generation

The model generates a new piano sequence by sampling from learned musical transition patterns.

### Melody-Conditioned Accompaniment

The model generates accompaniment around a given melody, attempting to preserve timing, harmonic fit, and musical structure.

## Evaluation

Generated outputs were evaluated using:

- Pitch distribution
- Rhythm and duration patterns
- Note density
- Polyphony
- Repetition and motif behavior
- Consonance
- Melody/accompaniment alignment
- Qualitative listening review

## Key Findings

- Simple random generation produced weak musical structure.
- Markov-style transition models created more coherent local patterns.
- Conditioning improved alignment between melody and accompaniment.
- Musical generation requires balancing repetition, variation, and timing stability.
- Evaluation benefits from both statistical metrics and qualitative listening.

## Tech Stack

- Python
- PrettyMIDI
- NumPy
- Pandas
- Matplotlib
- MIDI processing
- Probabilistic sequence modeling

## Repository Structure

```text
ghost-composer-symbolic-music-generation/
├── README.md
├── requirements.txt
├── notebooks/
├── reports/
├── figures/
├── outputs/
└── data/