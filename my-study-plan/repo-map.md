# Repository map

[Back to the plan](README.md)

## How the repository is organized

```mermaid
flowchart TD
    README["README.md<br/>Start here"]

    subgraph NAV["Navigation"]
        INDEX["INDEX.md<br/>full catalog"]
        GUIDE["STUDY_GUIDE.md<br/>reading routes + question paths"]
        LEARN["LEARN_WITH_AGENT.md<br/>AI study prompts"]
        GLOSS["GLOSSARY.md"]
    end

    subgraph CONTENT["Content: three source types kept distinct"]
        LEC["lectures/<br/>28 guides summarizing course material<br/>(17 lectures + companions)"]
        CON["concepts/<br/>~70 reusable ideas"]
        FN["field-notes/<br/>~65 contributor cases<br/>(experience, not course claims)"]
    end

    subgraph RUN["Runnable and supporting"]
        EX["examples/<br/>first-agent, react-trace,<br/>langgraph-orchestration,<br/>fail-closed-critic, queue-risky-step"]
        RES["resources/<br/>diagrams and licensed figures"]
        SCR["scripts/<br/>check-index, check-field-notes"]
    end

    subgraph META["Contributing and CI"]
        CONTRIB["CONTRIBUTING.md<br/>CODE_OF_CONDUCT.md"]
        GH[".github/<br/>PR template, issue templates,<br/>check-index workflow"]
        LIC["LICENSE (CC BY 4.0)<br/>LICENSE-CODE (MIT)"]
    end

    MINE["my-study-plan/<br/>personal 13-week plan + quizzes"]

    README --> INDEX & GUIDE & LEARN
    INDEX --> LEC & CON & FN
    GUIDE --> LEC & CON & FN
    LEC -- "explained by" --> CON
    LEC -- "practice connections" --> FN
    FN -- "applies" --> CON
    LEC -. "illustrated by" .-> EX
    LEC & CON & FN -. "figures" .-> RES
    GH -- "runs on PRs" --> SCR
    SCR -- "verifies new pages are linked" --> INDEX
    MINE -. "links into" .-> LEC & CON & FN
```

## Lecture sequence

```mermaid
flowchart LR
    subgraph F["Foundations"]
        L1["1 Agentic systems"] --> L2["2 LLMs for builders"]
    end
    subgraph B["Building agents"]
        L3["3 RAG"] --> L4["4 Tool use"] --> L5["5 Frameworks"] --> L6["6 Design patterns"] --> L7["7 Memory"] --> L8["8 Multi-agent"]
    end
    subgraph D["Data and optimization"]
        L9["9 Optimization"] --> L10["10 Terminal-Bench / Harbor"] --> L11["11 Agent data"] --> L12["12 Data selection"]
    end
    subgraph E["Evaluation and safety"]
        L13["13 Benchmarks"] --> L15["15 LLM-as-judge"] --> L17["17 Safety"]
    end
    subgraph A["Applications"]
        L18["18 Coding agents"] --> L19["19 Proactive agents"]
    end
    F --> B --> D --> E --> A
```

The groups follow the course map in the main README. There are no lecture guides numbered 14 or 16.
