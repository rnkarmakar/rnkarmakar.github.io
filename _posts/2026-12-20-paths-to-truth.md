---
title: "Paths to Truth in the Age of AI"
date: 2026-12-21 00:54:47 +0900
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

Let us first acknowledge that the meaning of research varies by field and even within the same field. For the average biologist, it is probably more important
to develop new drugs which are provably useful for curing diseases, than it is to completely understand the mechanism behind their working. For the average mathematician like
me, this is reversed. We tend to focus on completely understanding a theorem before finding applications (in theory or practice). And some mathematicians will
call this viewpoint too narrow, because we often end up using other people's work in our own before completely understanding it. 

But as a working definition of research, let us say that it is the act of <em>searching again</em>. Search for what, you say. I would say searching for the <em>truth</em>, whatever
that means. I take this viewpoint from Neel Nanda, who is a researcher in machine learning. 

<blockquote cite="https://www.alignmentforum.org/posts/cbBwwm4jW6AZctymL/my-research-process-key-mindsets-truth-seeking">
  <p>“Our ultimate goal in doing research is to uncover the truth about what’s really going on in the domain of interest.”</p>
  <p class="clarity-blog__quote-attribution">— Neel Nanda, <cite><a href="https://www.alignmentforum.org/posts/cbBwwm4jW6AZctymL/my-research-process-key-mindsets-truth-seeking">My research process: key mindsets for truth-seeking</a></cite></p>
</blockquote>

Truth can simply mean a fact about a physical phenomenon, a mathematical object, an emergent property of an AI model etc. You need to have a test 
defining <a href="https://en.wikipedia.org/wiki/Falsifiability">what it means for the fact to be false</a>, and you should be able to show that the fact resists all such tests for falsehood. In physics, that test might be an agreed upon set of experiments, in mathematics it is a logical proof of falsehood (or an automated way would be Lean verification).

## Paths to Truth {#paths}

Now although you need a test to establish truth, there can be less rigorous ways to <em>arrive at</em> the truth. For instance, the graph of <span class="clarity-blog__math" aria-label="y equals x squared"><var>y</var> = <var>x</var><sup>2</sup></span> tells me that a line segment
joining two distinct points on it will lie above it, a property called <em>convexity</em>. However, the mathematically acceptable way to prove it would be two write down the equations and derive this fact from definitions. Note that one could also have simply started from the definitions and arrived the same conclusion, but looking at the graph
simply makes it obvious. In that sense, visual reasoning is a more efficient way to arrive at the property of convexity than algebra, though <strong>the latter is the only way to establish its truth.</strong>

Visual reasoning in this example is a special case of this more general tool that humans have to arriving at the truth, called <em>intuition</em>. It is the fast implicit reasoning
that we do all the time. We can hear a Do and a Re in the same octave and correctly identify Re as being the higher pitch, although it would take a tuner to establish this for sure. We can read comments on X and feel positive sentiment towards a political leader even before we establish it for sure through elections.

And just like intuition, there are many more ways to arrive at truth. I want to talk about one particular way which sounds kind'a curious to me (just as an aside). 

At the time of writing of this post, the <span class="clarity-blog__math" aria-label="P equals NP"><var>P</var> = <var>NP</var></span> conjecture is still unresolved. Let assume that by next year, we invent a reasonable way to send significant amount of information back and forth in time (I am using this as a weak definition of time travel). And let us say that humanity does resolve <span class="clarity-blog__math" aria-label="P equals NP"><var>P</var> = <var>NP</var></span> sometime in the future. Then it
should be possible for someone in this future to <em>send back</em> a Lean-verifiable proof or disproof of the conjecture. In that case, humantiy would **have** the truth of the conjecture (or its negation), without going through any deductive or intuitive process at all! Note that this way of arriving at the truth is enabled by our physical world and is independent of the logical framework of math which is required to establish the truth.

## AI and Truth {#ai}

My view of the AI revolution is that it has significantly automated some ways of arriving at truth. I think it is safe to say that by now, frontier models have become
significantly better problem solvers than any single human being (and in some cases, all humans combined). They can reason about open conjectures in math and arrive at their
truth and falsehood in their own way. With the popularity of Lean rising, they even have a way to establish the truth. But notice what we have lost in the process: <strong>human understanding, which traditionally came earlier than proof, is no longer necessary to arrive at the truth.</strong> Human insight is no longer the only way to arrive at the truth of conjectures.

This is not only about math conjectures. It had been observed in chess through AI like AlphaZero, even before LLMs like ChatGPT became a thing. Humans traditionally pushed side pawns as an immediate attack, whereas the AI would push them just to leave a small <em>hook</em> on the side of the board that could weaken the opponent's king 20 or 30 moves later—something humans hadn't really been doing. Magnus Carlsen talked about it in detail in his podcast with Joe Rogan:

<blockquote cite="https://www.youtube.com/watch?v=ybuJ_nIXwGE&amp;t=6258s">
  <p>“Often, when you play against them, the moves that they make, they are not necessarily relevant as to what a human would do in that situation. Because we just think, we just think differently.”</p>
  <p class="clarity-blog__quote-attribution">— Magnus Carlsen, <cite><a href="https://www.youtube.com/watch?v=ybuJ_nIXwGE&amp;t=6258s">The Joe Rogan Experience #2275</a></cite></p>
</blockquote>

## Acceptable paths {#acceptable}

And so, while there are many paths to truth, and some of them have been automated by AI, there are only a few paths which are acceptable in some platforms. Let us say you are writing a paper that proves a conjecture. If you want to upload a preprint to arxiv, the bar is fairly low. It should not be complete nonsense, but it doesn't need to be logically correct, and it certainly doesn't need to be human-readable. An easy way to see this is that AI companies have recently posted several of their resolutions to famous conjectures on platforms like arxiv, but those papers still require significant effort on the part of researchers who struggle to understand the AI written proofs. On the other hand, a journal publication requires a fair amount of readability, and you can generally expect your paper to get rejected (or at least require a major revision) by a top journal in your field if you have not made an effort to write up the solution yourself.

## Role of humans {#humans}

It should then be clear that <strong>one of the roles of human researchers is to arrive at truth in a way accessible to humans but not to AI models.</strong> Current models don't seem to have a good theory of mind for their human users, and they struggle to explain their reasoning to us. But a human can understand the minds of other humans in their field better, and the onus is on them to <strong>show how a human could arrive at the same truth.</strong> Note that a particular advantage we have in this age is that we now have evidence or proof of truth before we make an effort to arrive at it - the AIs have helped us that way. We can now work hard towards opening up a path for other humans, knowing that the destination exists and has been discovered by another rational mind like ours. 

