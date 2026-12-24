---
layout: course
title: Communication Network Design
description: Laboratory of the MSc course at Politecnico di Milano on the design and optimization of communication networks.
instructor: Memedhe Ibrahimi (laboratory)
year: 2026
course_id: communication-network-design
---

## Overview

**Level:** MSc &nbsp;·&nbsp; **Institution:** Politecnico di Milano &nbsp;·&nbsp; **Role:** Laboratory instructor &nbsp;·&nbsp; **Academic year:** 2026/2027

In the laboratory, students model networks as graphs, write network design problems as integer linear programs (ILPs), and solve and compare them on reference topologies.

## PyNet2Plan, our open-source network design tool

The laboratory is based on **[PyNet2Plan](https://github.com/bonsai-lab-polimi/PyNet2Plan-lab)**, a network planning tool written in Python that we developed at the BONSAI Lab. It is inspired by [Net2Plan](https://www.net2plan.com).

- **Network and traffic modeling:** topologies are NetworkX graphs, and traffic matrices can be loaded from file or generated.
- **Optimization:** ILP models are written in PuLP and heuristics in NetworkX, each as a separate Python file that students can read and extend.
- **Graphical interface:** students run algorithms, inspect routes and link occupancy, simulate failures, and compare formulations.

The code, handouts and exercises are available on [GitHub](https://github.com/bonsai-lab-polimi/PyNet2Plan-lab).

## Laboratory activities

- **Lab 1:** introduction to the tool, networks as NetworkX graphs, and the splittable flow formulation
- **Lab 2:** the unsplittable flow formulation and the route formulation
- **Lab 3:** the route formulation with 1+1 protection
- **Lab 4:** elastic optical networks
