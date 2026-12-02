---
title: "GraphTrafficGPT: Enhancing Traffic Management through Graph-Based AI Agent Coordination"
collection: publications
category: preprints
permalink: /publication/2025-07-17-GraphTrafficGPT
date: 2025-07-17
status: preprint
venue: "arXiv:2507.13511"
authors: "Nabil Abdelaziz Ferhat Taleb, **Abdolazim Rezaei**, Raj Atulkumar Patel, Mehdi Sookhak"
excerpt: "LLM-based traffic management systems such as TrafficGPT rely on chain-based architectures that process tasks sequentially, reload context at each step and handle one query at a time. GraphTrafficGPT restructures this around a directed acyclic graph: tasks become nodes, dependencies become edges, and independent tasks execute in parallel. A centralized Brain Agent handles query decomposition, dependency analysis and agent coordination, dispatching to six specialized agents covering data retrieval, traffic analysis, visualization, SUMO-based simulation, workflow optimization and general queries. Against the original TrafficGPT, the architecture reduced token consumption by 50.2%, improved average response latency by 19.0%, and supported simultaneous multi-query execution with efficiency gains up to 23.0%, though simple visualization tasks, where graph-construction overhead exceeds the parallelization benefit, saw latency increases of 36–40%."
figure: GraphTrafficGPT.png
figure_alt: "GraphTrafficGPT diagram: a traffic query goes to a Brain Agent that builds a dependency graph (retrieve data, analyze volume, simulate timing) and combines the outputs into one integrated response."
figure_caption: "<b>Method.</b> A Brain Agent breaks a traffic query into tasks and places them in a dependency graph. Specialized agents run independent tasks in parallel and start dependent tasks when their prerequisites finish; the results are then combined into one response."
links:
  - label: "arXiv:2507.13511"
    url: "https://arxiv.org/abs/2507.13511"
---
