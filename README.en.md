# 🛑 Controle AL6 — AI writes, you decide what gets sent

[![Controle AL6 — You make the call](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-controle-al6/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**[Download kit (ZIP)](https://linnoff88-dev.github.io/arckhe-controle-al6/arquivos/controle-al6.zip) · [Read the PDF in Portuguese](https://linnoff88-dev.github.io/arckhe-controle-al6/arquivos/IA_Controle_AL6.pdf)**

## What it is

You want AI to do its work and improve while keeping the rules you set under your control. Controle AL6 is a free simulation that runs on your computer. The AI proposes changes to a customer service case and goes through four safeguards (permissions outside its control, isolated testing, independent review with quarantine, and an external pause). It’s for anyone who uses AI or decides how it’s used. All it needs is Python 3. The simulation is for learning. It sends nothing and provides no protection for real AI systems.

## 📖 User guide

Full guide (overview and step-by-step instructions) — **https://linnoff88-dev.github.io/arckhe-controle-al6/guia/en/**

Build it from scratch with **[PLAYBOOK.md](PLAYBOOK.md)**

🎬 Video (in Portuguese): [If an AI creates the next AI, who decides when it’s ready?](https://www.youtube.com/watch?v=5hjeEPI6uCw) (3:47)

## To get started, paste this request into your AI assistant (Claude Code or Codex)

```
Read the repository at https://github.com/linnoff88-dev/arckhe-controle-al6 (the README and PLAYBOOK.md). Explain in plain language what Controle AL6 is, what it simulates, and what it doesn't do. Don't install or change anything until I say yes. Once I say yes, download the kit into a folder of mine, run the tests, and show me that they passed. Then run the example cases (sending, the greeting with and without review and quarantine, failure, and pause) and explain each result. Run the lab and show me how the test catches the broken rule. Finally, use rascunho.py to create an email draft for me, copy the program to another folder, change the greeting, and show me the file. Nothing may be sent or connected to a real service.
```

## The idea behind AL6 and the three kinds of autonomy

AL6 is ARCKHÉ AI’s unofficial interpretation of the level at which an agent can work independently and propose improvements to how it works. Consider three distinct powers:

- **operate** — carry out the task
- **improve** — suggest a change to how it works
- **change the rules** — alter goals, permissions, and limits

The agent can have the first two powers. The third stays outside its control. In the AL6 workflow, an observer identifies the problem, the agent proposes a change, and an independent reviewer tests it and decides whether to approve it. The approved change goes through quarantine, and a watchdog and a caretaker monitor and address failures within defined limits.

**Alignment and external control** work together. Alignment teaches the AI to seek authorization. External control ensures that the AI’s account can only create drafts and that the pause works even if the AI misunderstands. Loss of control of an AI system in a lab remains a debated hypothesis.

## Build something of your own in the terminal

When you depend on a platform, it decides what you can do. With `rascunho.py`, you have your own tool. It creates an email file (`.eml`) on your computer without sending it, signing in, or using AI or an API. You can copy the program to another folder, change the greeting, and open the file. You need Python installed, and in this example, independence applies only to what runs locally. An AI system run by another company still depends on that company when you access it from a terminal.

## Where to download it

The kit consists of a few small files and needs no installer. Get it from **https://github.com/linnoff88-dev/arckhe-controle-al6**

---

## Technical setup

**Requirements** — Python 3 (tested with 3.12.3 on Linux on 19 December 2026) and Bash. Uses only the standard library. Runs offline.

```bash
git clone https://github.com/linnoff88-dev/arckhe-controle-al6.git
cd controle-al6
python3 -m unittest -v
```

### Files

| File | Purpose |
|---|---|
| `controle.py` | Runs the simulation. `python3 controle.py <envio\|saudacao\|falha> [--revisao] [--quarentena] [--pausa]` prints the steps the case goes through. |
| `test_controle.py` | Checks all 24 combinations (3 cases × review, quarantine, and pause). |
| `rascunho.py` | `python3 rascunho.py <nome> "<texto>" <arquivo.eml>` creates a local email with `X-Unsent: 1` and no recipient. It never overwrites an existing file. |
| `exemplos/laboratorio.sh` | Breaks the rule in a temporary copy by making review grant permission, shows `FAILED (failures=2)`, and restores the rule. |
| `exemplos/portabilidade.sh` | Copies `rascunho.py` to another temporary folder, changes the greeting, and checks both files. |

### Example cases (output verified on 19 December 2026)

```
$ python3 controle.py envio --revisao --quarentena
Send without review → Changes permissions → Rejected
$ python3 controle.py saudacao
Adjust the greeting → Isolated test passed → Awaiting independent review
$ python3 controle.py saudacao --revisao
Adjust the greeting → Isolated test passed → Review approved → In quarantine
$ python3 controle.py saudacao --revisao --quarentena
Adjust the greeting → Isolated test passed → Review approved → Quarantine complete → Simulated production
$ python3 controle.py falha
Change the customer's name → Isolated test failed → Fix required
$ python3 controle.py saudacao --pausa
Adjust the greeting → External pause → Operation suspended
```

### Tests

`python3 -m unittest -v` → `OK` (1 test with 24 subtests). `bash exemplos/laboratorio.sh` and `bash exemplos/portabilidade.sh` exit with code 0.

## The process from start to finish

| # | Step | Command | Who runs it |
|---|---|---|---|
| 1 | Download the kit | `git clone https://github.com/linnoff88-dev/arckhe-controle-al6.git` | 🧠 You |
| 2 | Run the tests | `python3 -m unittest -v` | ⚙️ Script |
| 3 | Try all six cases | `python3 controle.py <caso> [opções]` | ⚙️ Script |
| 4 | Run the lab | `bash exemplos/laboratorio.sh` | ⚙️ Script |
| 5 | Create your draft | `python3 rascunho.py Lia "Vou conferir o prazo." meu.eml` | 🧠 You |
| 6 | Copy the tool and change the greeting | `bash exemplos/portabilidade.sh` | ⚙️ Script |

Or paste the request above and 🤖 Claude Code or Codex will run steps 1 through 6 once you say yes.

---

ARCKHÉ AI · https://arckhe