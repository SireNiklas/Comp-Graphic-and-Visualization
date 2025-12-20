# CS 330 - Computational Graphics and Visualization Portfolio

This repository contains my work from CS 330, showcasing my 3D scene project and the design decisions behind it.

## Project Files

- **3D Scene ZIP folder** - Complete Visual Studio project with my 3D environment
- **Design Decisions document** - My approach to building the scene and the technical choices I made

## Reflection

### How do I approach designing software?

The 3D scene project developed my understanding of visual design in software systems. I approached the scene in layers - starting with basic geometry, then progressively adding lighting, textures, and materials. This iterative approach allowed me to build complexity gradually while maintaining a clear understanding of each component.

One key skill I developed was balancing visual quality against performance constraints. In 3D graphics, every decision has computational costs - polygon counts, shader complexity, light sources. This constraint-based thinking applies directly to system design, where understanding performance implications upfront prevents costly refactoring later.

The modular approach I used - separating rendering logic from scene data - is applicable across different types of software development. Breaking complex systems into testable, independent components creates more maintainable and scalable solutions.

### How do I approach developing programs?

This project reinforced the value of tight feedback loops. With OpenGL, state management errors compound quickly, so I adopted a workflow of frequent compilation and testing after each significant change. This caught issues early and prevented cascading bugs.

I implemented incremental development throughout - establishing one feature completely before adding the next. For example, implementing a single light source before adding additional lighting, or applying basic textures before refining materials. This approach provided clear milestones and prevented analysis paralysis.

My development strategy evolved through the milestones. Initially, I attempted to complete individual objects fully before moving forward. Later, I shifted to parallel development - completing all geometry first, then textures, then lighting. This gave better visibility into the overall composition and allowed for more cohesive scene design.

I also developed stronger skills in technical documentation interpretation. Understanding the graphics pipeline conceptually made OpenGL documentation significantly more accessible. This skill translates to working with other technical APIs and systems.

### How can computer science help me in reaching my goals?

This course provided foundational knowledge of rendering systems that applies directly to game development workflows. Understanding what happens during the compilation and rendering process helps when optimizing development pipelines and troubleshooting technical issues.

The mathematical foundations - transformation matrices, vector operations, coordinate systems - are fundamental concepts that appear across many domains in computer science. Understanding how 3D spaces work provides context for engine architecture and system design.

From an educational perspective, learning low-level graphics programming with OpenGL provides insight into how higher-level game engines work internally. This foundational knowledge supports better architectural decisions when building platform-level tools and systems.

Professionally, visualization skills are increasingly valuable for representing complex systems. Creating visual representations of pipelines, dependency graphs, or performance metrics makes technical information more accessible. The principles of information hierarchy and visual clarity learned through scene composition apply directly to UI development and data visualization.

The course also reinforced principles of user perception in interactive systems - how lighting affects presentation, how camera positioning influences experience, and how performance constraints shape design decisions. These insights apply to tool development and user-facing systems across the field.

## Technical Skills

Through this project I worked with:
- 3D scene composition and spatial design
- OpenGL rendering pipeline
- Texture mapping and materials
- Lighting and shader implementation
- Camera controls and perspective
- Performance optimization for real-time rendering
- Transformation matrices and coordinate systems

## Tools Used

- C++ for graphics programming
- OpenGL for rendering
- GLFW for window management
- GLM for math operations
- Visual Studio for development
