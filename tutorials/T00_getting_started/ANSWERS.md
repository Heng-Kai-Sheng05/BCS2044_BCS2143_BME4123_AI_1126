# T00 · Answers

**Name:Heng Kai Sheng**
**Student ID:QIU-202504-007969**
**Course code:BCS2143**

## Question 1 · Environment check

```text
(.venv) C:\Users\hengk\OneDrive\Documents\BCS2044_BCS2143_BME4123_AI_1126>python src\environment_check.py
Python 3.14.10  (C:\Users\hengk\OneDrive\Documents\BCS2044_BCS2143_BME4123_AI_1126\.venv\Scripts\python.exe)
  numpy       2.5.5
  pandas      3.1.1
  matplotlib  3.11.2
  seaborn     0.13.2
  sklearn     1.9.1
  dotenv      installed

AI laboratory environment is ready.
```

## Question 2 · Check results

```text
(.venv) C:\Users\hengk\OneDrive\Documents\BCS2044_BCS2143_BME4123_AI_1126>python tutorials\T00_getting_started\check_agent.py
PASS  percept=('A', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('A', 'Clean')  expected='Right'  got='Right'
PASS  percept=('B', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('B', 'Clean')  expected='Left'  got='Left'

4 of 4 checks passed.
```

## Question 3 · Explain it

1. Why is this a simple reflex agent and not a model-based agent?

   A simple reflex agent is suitable because the vacuum world is simple. It only needs the current location and the current room status to choose an action. It does not need to remember past information or maintain an internal state.

2. A situation where the agent behaves badly, and the extra information that would fix it:

   One situation where the agent may behave badly is when the other room becomes dirty while the agent is in the current room. The agent cannot know this because it only perceives its current location and the status of the current room. To improve it, we can add an internal state to remember the previous status of both rooms.

---

## AI use declaration

Tick one and describe briefly. Be honest: using AI is allowed, hiding it is not.

- [ ] I did not use any AI tool for this tutorial.
- [ x ] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
|Q2, Q3|ChatGPT|Asked for explanations of Python syntax, the reflex agent rules, and refer the answer from ChatGPT|Implemented the function myself, ran the provided test script, and checked all four test cases.|
