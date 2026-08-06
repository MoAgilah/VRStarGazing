# VR Stargazing

A modern Unity astronomy visualisation project that demonstrates data-driven rendering, procedural star generation and interactive celestial simulation.

VR Stargazing explores the engineering principles behind real-time astronomical visualisation by transforming the Bright Star Catalogue into an interactive three-dimensional night sky. Rather than manually constructing celestial environments, the project generates stars procedurally through catalogue processing, coordinate conversion, spectral classification and custom rendering while supporting interactive constellation visualisation.

The project focuses on software engineering and astronomical simulation rather than producing a finished virtual reality experience, providing a foundation for future refactoring that reflects my own engineering practices while expanding the simulation to include planets and additional celestial bodies.

---

## The Engineering Problem

Astronomical visualisation requires significantly more than displaying points in three-dimensional space. Raw catalogue data must be interpreted, celestial coordinates converted into spatial positions, stellar properties transformed into visual characteristics and thousands of objects generated efficiently while remaining interactive in real time.

VR Stargazing addresses this challenge by organising astronomical data processing, procedural rendering and constellation visualisation into focused systems that leverage Unity's component architecture. The completed implementation will later be refactored into a cleaner, more modular design while expanding the simulation to support virtual reality, planetary systems and additional astronomical datasets.

---

## Project Architecture

<p align="center">
  <img width="500" alt="VRStargazing" src="https://github.com/user-attachments/assets/e632659d-5301-4617-ba69-7f13c6ee7e40" />
</p>

The project is organised around a data-driven rendering pipeline that separates astronomical data processing, procedural star generation, constellation visualisation and user interaction. Runtime systems transform catalogue data into an interactive three-dimensional environment while maintaining clear boundaries between simulation data, rendering and presentation.

---

## Architecture Goals

The project was designed to demonstrate:

- Astronomical data processing
- Procedural rendering
- Data-driven visualisation
- Runtime scene generation
- Mathematical coordinate conversion
- Custom shader development
- Interactive constellation systems
- Separation of concerns

Although demonstrated using Unity, these engineering principles are transferable to scientific visualisation, simulation software and other data-driven rendering applications.

---

## Key Features

- Bright Star Catalogue binary data processing
- Real-time procedural star field generation
- Astronomical coordinate conversion
- Spectral classification and colour mapping
- Magnitude-based star sizing
- Interactive constellation visualisation
- Custom shader-based star rendering
- Modular astronomical visualisation systems

---

## Technologies & Engineering Practices

### Development

- Unity
- C#
- Universal Render Pipeline
- ShaderLab / HLSL
- Visual Studio 2022
- Git

### Engineering Practices

- Data-Driven Architecture
- Procedural Generation
- Mathematical Simulation
- Real-Time Rendering
- Object-Oriented Design
- Separation of Concerns
- Modular Architecture
- Incremental Refactoring

---

## Architecture Highlights

- Data-driven rendering pipeline
- Procedural star generation
- Astronomical coordinate conversion
- Runtime constellation visualisation
- Clear separation between data processing and visual presentation

---

## Engineering Outcome

VR Stargazing demonstrates how astronomical catalogue data can be transformed into an interactive real-time visualisation using Unity. By combining binary data processing, coordinate conversion, procedural generation and custom rendering, the project establishes a modular foundation for astronomical simulation while providing the basis for future refactoring, virtual reality support and the addition of planets and other celestial bodies.

---
