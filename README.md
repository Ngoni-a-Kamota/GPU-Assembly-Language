# Predict, Then Step: An 8086 Register-Prediction Stepper

**SCS 1216 – Computer Architecture and Organisation**
**Assignment 1: Research Project Scoping**
National University of Science and Technology (NUST), Department of Computer Science

**Group:** Group 6 (Topic 6: Assembly language)
**Organisation (case):** NUST and other state universities and polytechnics

## Group members

| Name | Registration number |
| --- | --- |
| Mitchelle Ncube (Thandeka) | N02640594W |
| Albertina Khalezha | N02640273M |
| Rumbidzai Vito | N02644426W |
| Ngonidzashe A Kamota | N02649806L |
| Clayton Pise | N02640210T |
| Christnancia T Manjeya | N02640243F |
| Phiri Cassandra M | N02645328A |
| Hopewell T Musiiwa | N02644375V |
| Blessing T Runganga | N02640716A |
| Thabile Mguni | N02640572S |
| Patrick Mutesva | N02643611L |
| Ellen Rudo Fushai | N02640389E |
| Simango Nyashadzashe | N02644235S |
| _[add member 14]_ | _[reg. no.]_ |
| _[add member 15]_ | _[reg. no.]_ |

## Research question

Does a Python step-through tool for short 8086 programs produce the same register values as a hand trace at every step?

## Aim

To build a Python tool that steps through short 8086 programs one instruction at a time and scores a student's register predictions, and to check that its register values match hand-traced values.

## Objectives

1. Choose five short 8086 programs from an openly licensed source (naming the source and its licence), and hand-trace each one, recording the register values after every instruction.
2. Build a Python stepper that runs those programs one instruction at a time and scores a student's predicted register values after each step.
3. Evaluate the tool by comparing its register values with the hand traces for all five programs. The hand trace is the baseline. Success means every register value matches at every step; any mismatch is explained and fixed or listed as a limit.

## Limits

- The tool is a learning aid for stepping through and predicting. It is not a tool for writing assembly programs.
- It only supports the instructions used in our five test programs, so it cannot tell you how other 8086 programs behave.
- Our test programs are short, so a pass here does not show the tool is correct for larger programs.

## Repository contents

- `docs/team-plan.md`: who does what and our meeting times
- `docs/ai-use-log.md`: which AI tools we used, what we asked, and what we changed or checked
- `README.md`: this file

Source code, test programs and hand traces will be added as we build the project.

## Tools

Python and free tools only. Software only, no hardware. Runs on a student laptop with no admin priviledges required
