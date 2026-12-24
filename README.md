# Sequencing System

A small sequencing system for Unity: build a list of actions in the inspector and run them in order, for cutscenes or scripted moments.

## What's in it

- `Action` — a serializable action with a type and timing. Types: play animation, play audio clip, enable GameObject, disable GameObject, move camera to a position.
- `SequenceManager` — runs the action list and drives the Animator, AudioSource, target objects and cameras.

## Running it

Unity 2021.3.0f1. Add `SequenceManager` to a GameObject, fill the action list, press Play.

## Notes

Personal prototype, written to keep one-off cutscene logic out of gameplay scripts.
