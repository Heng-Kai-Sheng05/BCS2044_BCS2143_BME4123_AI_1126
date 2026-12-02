# T00 · Answers

**Name:Heng Kai Sheng**
**Student ID:QIU-202504-007969**
**Course code:BCS2143**

## Question 1 · Environment check

Python 3.14.10  (C:\Users\hengk\Downloads\AI Tutorial\BCS2143-QIU-202504-007969\.venv\Scripts\python.exe)
  numpy       2.5.5
  pandas      3.1.2
  matplotlib  3.11.2
  seaborn     0.13.2
  sklearn     1.9.1
  dotenv      installed

AI laboratory environment is ready.

## Question 2 · Check results

reflex_vacuum_agent is not complete yet. Open agent.py and finish the TODO.

## Question 3 · Explain it

1. Why is this a simple reflex agent and not a model-based agent?

   It makes decisions based only on its current location and the status of the current square. It does not remember previous actions or maintain an internal model of the environment.

2. A situation where the agent behaves badly, and the extra information that would fix it:

   The agent may move unnecessarily between two squares even when both are already clean. Remembering which squares have already been cleaned would help it make better decisions.

---

## AI use declaration

Tick one and describe briefly. Be honest: using AI is allowed, hiding it is not.

- [ ] I did not use any AI tool for this tutorial.
- [ yes ] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| Why does my cloned repository say matplotlib and pandas are not installed? | ChatGPT | Asked why previously installed libraries were not available in the new virtual environment. | Checked the active Python environment and learned that I needed to install the required libraries again. |
| How do I install the required libraries? | CMD / ChatGPT | Accepted the explanation of using requirements.txt to install dependencies. | Ran python -m pip install -r requirements.txt in the activated virtual environment. |
