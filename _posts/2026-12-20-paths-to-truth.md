---
title: "Paths to Truth in the Age of AI"
date: 2026-12-26 09:00:00 +0900
description: "A perspective on how humans arrive at truth and what this means in the age of AI"
tags: [AI, research, logic, intuition]
clarity_demo: true
---

Recently, I have been thinking a lot about what role humans play in the age of AI. I am a researcher, so I find myself asking this often. In recent
years, humans have lost the monopoly in grounded reasoning about our world. AI's are able to do this and a lot more. Why then, are we humans needed 
to be involved in this process of research, at all?

<!--more-->

<nav class="clarity-demo__toc" aria-label="On this page">
  <strong>On this page</strong>
  <div>
    <a href="#goal">Goal of Research</a>
    <a href="#paths">Paths to Truth</a>
    <a href="#ai">AI and Truth</a>
    <a href="#acceptable">Acceptable paths</a>
    <a href="#humans">Role of humans</a>
  </div>
</nav>

## Goal of Research {#goal}

Let us first acknowledge that the meaning of research varies by the field and even within the same field. For the average biologist, it is probably more important
to develop new drugs which are provably useful for curing diseases, than it is to completely understand the mechanism behind its working. For the average mathematician like
me, this is reversed. We tend to focus on completely understanding a theorem before finding applications (in theory or practice). And some mathematicians will
call this viewpoint too narrow, because we often end up using other people's work in our own before completely understanding it. 

But as a working definition of research, let us say that it is the act of "searching again". Search for what, you say. I would say searching for the truth, whatever
that means. I take this viewpoint from Neel Nanda, who is a researcher in machine learning. 

"Our ultimate goal in doing research is to uncover the truth about what’s really going on in the domain of interest."
(<a href="https://www.alignmentforum.org/posts/cbBwwm4jW6AZctymL/my-research-process-key-mindsets-truth-seeking">https://www.alignmentforum.org/posts/cbBwwm4jW6AZctymL/my-research-process-key-mindsets-truth-seeking</a>)

Truth can simply mean a fact about a physical phenomenon, a mathematical object, an emergent property of an AI model etc. You need to have a test 
defining <a href="https://en.wikipedia.org/wiki/Falsifiability">what it means for the fact to be false</a>, and you should be able to show that the fact resists all such tests for falsehood. In physics, that test might be an agreed upon set of experiments, in mathematics it is a logical proof of falsehood (or an automated way would be Lean verification).

## Paths to Truth {#paths}

Now although you need a test to establish truth, there can be less rigorous ways to "arrive at" the truth. For instance, the graph of "y=x^2" tells me that a line segment
joining two distinct points on it will lie above it, a property called "convexity". However, the mathematically acceptable way to prove it would be two write down the equations and derive this fact from definitions. Note that one could also have simply started from the definitions and arrived the same conclusion, but looking at the graph
simply makes it obvious. In that sense, visual reasoning is a more efficient way to arrive at the property of convexity than algebra, though the latter is the only way to establish its truth.

Visual reasoning in this example is a special case of this more general tool that humans have to arriving at the truth, called "intuition". It is the fast implicit reasoning
that we do all the time. We can hear a Do and a Re in the same octave and correctly identify Re as being the higher pitch, although it would take a tuner to establish this for sure. We can read comments on X and feel positive sentiment towards a political leader even before we establish it for sure through elections.

An just like intuition, there are many more ways to arrive at truth. I want to talk about one particular way which sounds kind'a curious to me (just as an aside). 

At the time of writing of this post, the P=NP conjecture is still unresolved. Let assume that by next year, we invent a reasonable way to send significant amount of information back and forth in time (I am using this as a weak definition of time travel). And let us say that humanity does resolve P=NP sometime in the future. Then it
should be possible for someone in this future to "send back" a Lean verifiable proof or disproof of the conjecture. In that case, humantiy would **have** the truth of the conjecture (or its negation), without going through any deductive or intuitive process at all! Note that this way of arriving at the truth is enabled by our physical world and is independent of the logical framework of math which is required to establish the truth.

## AI and Truth {#ai}

My view of the AI revolution is that it has significantly automated some ways to arrive at truth. I think it is safe to say that by now, frontier models have become
significantly better problem solvers than any single human being (and in some cases, all humans combined). They can reason about open conjectures in math and arrive at their
truth and falsehood in their own way. With the popularity of Lean rising, they even have a way to establish the truth. But notice what we have lost in the process - human understanding/intuition/insight which traditionally came earlier than proof of truth, is no longer necessary to arrive at the truh. And it seems to be popular practice now to read AI generated proofs and try to "arrive at the same result" in a human-understandable way.

This is not restricted just to math conjectures. Let us take experiments for instance, in the field of machine learning. 

## Acceptable paths {#acceptable}

## Role of humans {#humans}

---

The visual and interaction examples are original, lightweight implementations inspired by the patterns shown in [Clarity](https://shikun.io/projects/clarity). They do not use Clarity’s source files or assets at runtime.
