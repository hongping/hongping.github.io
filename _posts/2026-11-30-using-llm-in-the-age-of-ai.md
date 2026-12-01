---
title: From Vibe Coding to AI Workflow Engineering
date: 2026-11-30
published: false
---
As 2026 draws to a close, I find myself looking back at some of my posts from 2025, when I first started playing around with what we now commonly call vibe coding. 

It is quite remarkable how much has changed in just one year.

Back then, the excitement was largely around having AI generate code from natural language instructions. Describe what you wanted, let the AI write some code, run it, and iterate until you got something working. It was fascinating, sometimes surprisingly effective, and occasionally frustrating. 

Fast forward to today, and the landscape has evolved far beyond simply asking AI to write code.

We've seen the emergence of various development methodologies aimed at bringing more discipline and structure to AI-assisted development. Specification-driven development, planning before implementation, and iterative plan-feedback-develop loops have become increasingly important in governing how AI agents approach complex tasks.

The tooling ecosystem has evolved just as rapidly. Anthropic introduced MCP (Model Context Protocol), providing a standardized way for AI applications to interact with external tools and data sources. Then came SKILL-based approaches, giving agents a structured way to acquire domain-specific instructions and capabilities through progressive disclosure.

What started as an experiment in getting AI to write code has gradually evolved into something much bigger: designing workflows, orchestrating agents, managing context, and establishing engineering practices around autonomous execution.

![](assets/img/ai_dev_timeline.jpg)

# What Matters More Than the Tools

With so many tools, frameworks, and methodologies emerging, it is easy to get caught up in figuring out which one to use. Sometimes, there are so many options that we spend more time deciding what framework to follow than actually getting the work done. Worse, we may end up layering one methodology on top of another, making the workflow unnecessarily complicated.

And as LLMs and agents continue to improve, some of the approaches we previously considered essential may become less relevant. A more capable model might be able to handle tasks that once required elaborate prompting or multiple layers of orchestration. We shouldn't be adopting tools and frameworks just because they are available or popular.

I think the more important question now is: **What is the workflow we want AI to operate in?**

Rather than focusing solely on how to prompt an agent or which framework to adopt, we should think about how to set it up to accomplish a task reliably. What context does it need? Which skills and tools should it have access to? What instructions and constraints should we give it? How should the task be broken down? And, perhaps most importantly, how do we verify the outcome before signing off?

In other words, we need to plan the work before handing it over to AI.

## From prompting to planning the workflow

Interactive prompting is not necessarily a bad thing. In fact, it is often the quickest way to explore an idea, clarify requirements, or get an initial prototype working. I still find it useful.

However, when we start relying on AI for repeatable engineering tasks, an entirely interactive approach has its limitations. The outcome can depend heavily on the conversation, the context accumulated along the way, and the decisions made during the interaction. It can be difficult to reproduce the same process, understand why a particular result was produced, or consistently achieve the same quality.

For tasks that we intend to repeat or use in a real engineering workflow, I would rather have a defined process. That doesn't mean every step needs to be rigidly scripted, or that humans should stop interacting with agents. It means we should have a clear understanding of what needs to happen, what information the agent needs, what it is allowed to do, and how we determine whether it has done the job correctly.

Just as importantly, we need traceability. An agent shouldn't simply hand us a final result and say it is done. We should be able to understand what it did, which specifications and instructions it followed, what decisions it made along the way, and why it made them. When something goes wrong, we need to be able to trace the execution, identify where things went off track, and understand what needs to change.

Without this visibility, improving an AI workflow becomes largely guesswork. Was the specification misunderstood? Was the wrong context provided? Did the agent make an incorrect assumption, select an unsuitable skill, or simply fail during execution? We need enough evidence to answer these questions and use what we learn to improve the workflow.

This is where I think the human role becomes increasingly important. We are not simply providing instructions and waiting for the output. We are designing the working environment, defining how the work should be carried out, and acting as the gatekeeper of the result.

## The human is still accountable

As we become more reliant on AI, we also need to become more deliberate about what we delegate to it.

Not every task should be handed over autonomously. Some tasks can be executed with little supervision, while others need explicit constraints, validation, or human approval before proceeding. We need to distinguish between what AI can do independently, what needs to be guarded, and what must remain subject to human review.

This is particularly important when it comes to signing off the outcome.

Let's be honest: how many of us have looked at AI-generated code, skimmed through the changes, and given it an LGTM (Looks Good To Me)? We may have saved time generating the code, but that doesn't mean we have established confidence in what was generated.

We cannot simply treat an agent's successful execution or its own claim of completion as evidence that the task was done correctly. We need to know what to check, how to test it, and what evidence is sufficient for sign-off.

The human should not necessarily be reviewing every single line of generated output. But the human should be responsible for defining the acceptance criteria, establishing the necessary checks, reviewing the evidence, and making the final decision.

Ultimately, we still have to put our name behind the result. ***An AI agent might do the work, but it doesn't take responsibility for the outcome.***

## AI workflow verification: Trust, but verify

Coming from a design verification background, I find this particularly interesting. In hardware development, we don't just implement an RTL design and hope it works. We build testbenches, develop test cases, run regressions, measure coverage, and qualify the design before signing off.

Why should we treat AI workflows any differently?

An AI workflow is also an engineering system. It consists of models, context, instructions, skills, tools, and execution logic. All these pieces interact to produce an outcome. A workflow that works once doesn't necessarily mean it works consistently, or that it will continue to work when one of its components changes.

I believe we should start treating AI workflows as something that needs to be verified.

First, we need to establish test cases that represent the tasks the workflow is expected to handle. These should cover not only the expected use cases, but also boundary conditions, ambiguous instructions, unexpected inputs, and failure scenarios. We can use A/B testing to compare different skills, MCP integrations, prompts, or workflow configurations and determine whether they actually deliver the intended behavior. Having a skill or MCP server available doesn't mean it is necessarily being used correctly or adding value.

Second, we need regression testing. This becomes particularly important as the underlying models and agent harnesses evolve. A new model might perform better on general reasoning but behave differently when following a particular skill. A new harness might change tool-calling behavior or execution flow. Even a seemingly minor change to context or instructions can affect previously working scenarios. We need to know whether these changes improve the workflow or introduce regressions.

Of course, unlike traditional software, AI workflows are often non-deterministic. We shouldn't necessarily expect identical outputs every time a test is run. Instead, regression should focus on whether the results continue to satisfy the same specifications, acceptance criteria, constraints, and quality thresholds. The wording or implementation might differ, but the outcome should still meet the intended requirements.

Third, verification should drive a continuous feedback loop. The purpose isn't just to identify whether a workflow passes or fails, but to understand why and use that information to make it better. Perhaps a skill needs tuning, the agent needs more relevant context, or the instructions need to be clarified. Sometimes, the opposite is true: we need to remove unnecessary or outdated context, resolve conflicting instructions, or prune information that is distracting the agent and leading it in the wrong direction. Simply feeding an agent more information doesn't necessarily make it smarter. Context quality matters just as much as context quantity.

We should use the findings from testing and actual execution to continuously refine the workflow, then run the tests again to confirm that the changes really improved things without introducing new problems. This creates a feedback loop of execution, evaluation, refinement, and regression.

Fourth, we need benchmarking and qualification. We should have measurable criteria to evaluate whether a workflow is good enough for its intended purpose. Does it produce correct results? Does it follow the specifications? Is it consistent across repeated runs? Does it respect constraints and permissions? Can it recover from failures? How much time and resources does it consume?

The qualification criteria will naturally differ depending on the task. A workflow generating a simple script doesn't need the same level of scrutiny as one modifying production RTL or handling critical engineering decisions. But there should be an explicit basis for deciding whether we can trust a workflow enough to use it.

This also means we should evaluate the entire workflow, not just the LLM. A capable model doesn't guarantee a capable agent. The skills, context, MCP integrations, harness, and orchestration all contribute to the result. We need to understand how these components work together.

Ultimately, I see an opportunity to bring some of the engineering discipline we already apply to hardware development into AI-assisted development. We shouldn't be satisfied with an agent completing a task once and declaring success. We should be able to demonstrate that the workflow works, understand its limitations, and have evidence that it continues to work as the underlying components evolve.

***Using AI without verification is not automation. It's just gambling with better tools.***

## It's the workflow, not the tools

Looking back at how I started with vibe coding in 2025, the change has been quite remarkable. We've gone from asking AI to generate code to orchestrating agents that can plan, use tools, and execute increasingly complex tasks.

There will undoubtedly be more capable models, better tools, and new frameworks coming our way. Some of today's popular methodologies may even become obsolete as the models improve.

I don't think we need to chase every new development. What matters more is understanding how to put these capabilities to work: planning the workflow, providing the right context, establishing the necessary guardrails, making execution traceable, and continuously verifying and improving the results.

As we delegate more work to AI, our responsibility doesn't become smaller. If anything, it becomes more important. We may no longer be the ones writing every line of code, but we are still responsible for the decisions, the quality, and the final outcome.

The real skill is no longer just knowing how to get AI to do the work. It's knowing how to make sure the work gets done right.