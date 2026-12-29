---
title: "Beyond the Prompt: My Thoughts on Proactive AI Agents"
description: "What happens when AI stops waiting for a prompt? A perspective on contextual memory, computer-use agents, human control, and the next generation of computing."
pubDate: 2026-12-29
---

I've been thinking about what the computer might look like in a few years. Not necessarily what the hardware will look like, but how we will interact with it.

Most AI assistants today are reactive. I have an intention, formulate a prompt, submit it, and wait for a response. This is already a useful interaction model, but it requires me to know what I want, recognize that AI can help, and explain enough context for it to be useful.

What if an assistant could recognize some of those opportunities before I ask?

I think proactive AI agents represent an interesting direction for human-computer interaction. The goal is not to automate everything. It is to reduce the distance between having an intention and being able to act on it.

## From responding to anticipating

Imagine working on a software project. You have a code editor, a browser with documentation, and a terminal open. You've been working on a problem for a while, and a build fails.

A reactive assistant waits until you copy the error into a chat. A proactive assistant could recognize the situation, understand the relevant context, and offer to investigate the failure.

The important distinction is that it should offer help, not assume that it has permission to start changing files.

This might seem like a small difference, but it changes where the interaction begins. Instead of the human initiating every AI interaction, the system becomes capable of identifying moments when assistance might be valuable.

I find that idea compelling because computers already contain much of the context needed to make useful suggestions. The challenge is deciding which context is relevant and when to act on it.

## Memory is more than a conversation history

For proactive assistance to work well, an agent needs some understanding of what its user is doing, what they have done recently, and what they are trying to accomplish.

I don't think that simply collecting more data is the answer. Useful memory should be selective, inspectable, and under the user's control. An assistant should be able to distinguish a temporary task from a long-term preference, recognize when information is outdated, and let the user correct or remove what it remembers.

A particularly interesting question is whether such systems can learn from feedback. If I regularly dismiss a type of suggestion, the assistant should become less likely to interrupt me with it. If a suggestion genuinely helps, that is a different kind of signal.

Contextual memory could make agents feel more personal without requiring users to explain themselves from scratch every time.

## From suggestions to computer use

There is another piece of this puzzle: the ability to interact with software.

A recommendation is useful, but being able to turn it into an action can remove additional friction. An assistant might offer to open a relevant document, organize a set of tabs, or prepare a change for review.

I've been exploring this interaction model through [Anticipate](/projects/anticipate), an experimental macOS assistant focused on proactive suggestions, contextual memory, and user-approved computer interaction.

One approach I'm interested in is using accessibility interfaces to understand and interact with existing applications. These interfaces can expose structured information about interface elements, such as buttons and text fields, although their coverage and reliability vary between applications. Visual understanding can complement that approach when structure is unavailable.

The interaction model I want to explore is straightforward:

1. Observe relevant context within boundaries the user understands.
2. Identify a potentially useful action.
3. Explain what the agent proposes to do and why.
4. Ask for approval when the action calls for it.
5. Execute within the approved scope and make the result visible.

This makes the difference between an assistant that acts on a person's behalf and one that acts in their place.

## The importance of knowing when not to help

Perhaps the hardest part of proactive AI is deciding when to remain silent.

A system that continuously predicts what I might want could quickly become more distracting than useful. A suggestion that arrives at the wrong moment can interrupt concentration. A confident but incorrect inference can lead to wasted time or worse.

This is why I think proactive systems need to be evaluated differently from conventional question-answering assistants. Beyond task success, I would like to explore questions such as:

- How often are suggestions relevant, and how often are they unnecessary?
- Does the assistant reduce time and effort compared with a reactive baseline?
- How much interruption does it introduce?
- Can users understand why it made a suggestion, decline it, and control what it observes?
- Does it execute approved tasks reliably, and how does it recover from mistakes?

An agent that achieves high task completion but constantly interrupts its user may not be a particularly good assistant.

## What comes next?

As a student of Human-Centered AI, I'm interested in the intersection of technical capabilities and the experience of using them. Building an agent that can do something is an engineering problem. Determining whether it should do it, and how the human should remain involved, is a different problem.

I don't know exactly what the next generation of computers will look like. But I think the transition from reactive tools to contextual, proactive assistants could be one of its defining changes.

The best version of that future, in my view, is not a computer that takes over. It is one that understands enough about what we are trying to accomplish to offer help at the right moment, and respects our decision when we don't want it.

That's a direction I'd like to keep exploring.
