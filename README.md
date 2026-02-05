# AI_Automation_workflow

The "Writer-Critic-Refiner" Iterative Content Agent is a multi-agent system that uses reflection and iteration, a core concept of advanced agentic design. It autonomously generates and improves a piece of content. I have engineered a system of prompts, where each "agent" (an n8n node) has a distinct persona, goal, and set of instructions that builds upon the previous one.
This workflow mimics a human editorial team: 
1. The "Drafter" Agent: Generates the initial article. 
2. The "Critic" Agent: Reviews the draft against a strict rubric. 
3. The "Refiner" Agent: Rewrites the draft to fix the Critic's feedback.
