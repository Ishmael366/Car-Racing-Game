# Car Racing Game

A three-dimensional car-racing project built around completing a track against the clock.

## Build and run

This repository contains the available project source/assets. Consult `docs/Source-README.md` for the original setup requirements.

## Project files

The actual source files, configuration, and included assets are stored in this repository. Original documentation is retained under `docs/Source-README.md` when supplied. Original license and copyright notices remain with the source.

## Local Unreal editor setup

Download and extract the repository ZIP, then open `CarRacingGame.uproject` with Unreal Engine 5.0. The engine version was read from the included assets. Enable the bundled engine Chaos Vehicles plugin if prompted. The included vehicle map is configured as the startup map. Use Play to inspect the source scene, then Platforms → Windows → Package Project to attempt a Windows build. A successful editor import and packaged build have not been tested. Original asset dependencies may still require setup.

## Included controls

The missing input settings have been restored against the event names in the original SportsCar Blueprint: WASD movement, Space handbrake, mouse horizontal look, R reset, and C camera switch. This is a configuration repair; a successful Play test has not been performed.
