# T01 · Answers

**Name:Heng Kai Sheng**
**Student ID:QIU-202504-007969**
**Course code:BCS2134**

## Question 1 · PEAS for the smart irrigation controller

| PEAS | Your answer (at least two items each) |
|---|---|
| **P**erformance measure | 1. Healthy plants 2.Minimum water consumption|
| **E**nvironment | 1.Campus gardens 2.Soil and plants|
| **A**ctuators | 1.Water valves 2. Irrigation pumps|
| **S**ensors | 1.Soil moisture sensors 2.Weather forecast data|

## Question 2 · Environment properties

| Property | Your choice | Reason (one line) |
|---|---|---|
| Fully or partially observable | Partially Observable| The sensors cannot measure the soil moisture in every part of the garden.|
| Single or multi-agent | Single-agent| 

One central irrigation controller makes decisions for all garden zones.|
| Deterministic or stochastic | Stochastic| Weather conditions and other environmental factors can make watering results unpredictable.|
| Episodic or sequential |Sequential| 

Today's watering affects the soil moisture and decisions made tomorrow.|
| Static or dynamic | Dynamic| 

The weather and soil moisture can change while the agent is making decisions.|
| Discrete or continuous | Continuous| Soil moisture can have many continuous values, such as 20.5% and 20.55%.|

## Question 3 · Model-based agent

Paste the output of `check_model_based_agent.py`:

(.venv) C:\Users\hengk\Downloads\AI Tutorial\BCS2143-QIU-202504-007969>python tutorials\T01_intelligent_agents\check_model_based_agent.py
PASS  Dirty square is cleaned
PASS  Moves on while B is unknown
PASS  Cleans A, moves, finds B clean, stops
PASS  Starts in B, cleans both, stops

4 of 4 checks passed.

(.venv) C:\Users\hengk\Downloads\AI Tutorial\BCS2143-QIU-202504-007969>python tutorials\T01_intelligent_agents\check_model_based_agent.py
PASS  Dirty square is cleaned
PASS  Moves on while B is unknown
PASS  Cleans A, moves, finds B clean, stops
PASS  Starts in B, cleans both, stops

4 of 4 checks passed.

In one or two sentences: what does the internal state let this agent do that the simple reflex agent in T00 cannot?

The internal state allows the agent to remember the previous status of both squares, even when it is not currently there. Unlike the simple reflex agent, it can know when both squares are clean and stop moving by returning `NoOp`.

---

## AI use declaration

- [ ] I did not use any AI tool for this tutorial.
- [ yes] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| Q1 | ChatGPT | Asked for explanations of PEAS components. | Selected and organized the PEAS elements myself. |
| Q2 | ChatGPT | Asked for explanations of the six environment properties. | Answered the questions and checked my understanding. |
| Q3 | ChatGPT | Asked for guidance on implementing a model-based reflex agent. | Wrote and tested the act() method myself using the provided test script. |
