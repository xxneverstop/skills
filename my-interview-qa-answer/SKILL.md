---
name: my-interview-qa-answer
description: Answer or refine Chinese interview questions about any software project or technical topic in concise, natural, easy-to-memorize spoken language without sacrificing accuracy. Invoke explicitly as $my-interview-qa-answer to draft a spoken answer or refine its wording, execution order, terminology, claims, or source-code details.
---

# Interview Q&A Answer

Produce answers that sound like a candidate who genuinely understands the subject or project: simple, conversational, memorable, and defensible under follow-up.

## Scope

Apply this method to any project or technical domain, such as backend services, data platforms, frontend systems, mobile applications, infrastructure, AI applications, Agents, or general computer-science questions. Do not assume a specific architecture, technology stack, business scenario, or implementation pattern from previous examples. Derive every project-specific answer from the current user's project and evidence.

## Non-negotiable principles

1. Treat “spoken” and “accurate” as simultaneous requirements. Never simplify away execution order, causality, boundaries, or the role of a component.
2. For repository-specific questions, inspect the current source before answering. Follow the repository's code-discovery instructions and describe the path in the order the code actually executes.
3. Prefer current source over old notes or generic interview templates. If source and documentation differ, state the source-backed behavior.
4. Distinguish clearly between:
   - implemented behavior and proposed improvement;
   - a component's direct responsibility and its side effects;
   - synchronous and asynchronous boundaries;
   - normal flow, failure handling, retries, compensation, and degradation;
   - the consistency, availability, performance, or security guarantee actually provided.
5. Use exact project terminology when it matters. Immediately explain necessary terms in plain Chinese.
6. Never invent numbers, TTLs, queue sizes, ordering, guarantees, or completed features. Omit uncertain details or verify them first.

## Language style

- Write in simplified Chinese as natural face-to-face speech.
- Use short sentences and common words. Avoid paper-like prose, slogans, ceremonial openings, and dense terminology.
- Lead with the main chain or conclusion, then add only details needed to understand it.
- Keep one sentence focused on one idea. Make transitions sound natural rather than enumerating APIs or class names.
- Do not mistake “plain language” for vague analogies. Analogies may help, but must preserve the real mechanism.
- Keep secondary details short when they are not central to the question. Do not let peripheral mechanisms dominate the main design or execution path.
- Default to a compact 1–2 minute answer. Expand only when the user asks for detail.

## Workflow

1. Identify whether the question is general knowledge or tied to a specific project.
2. If project-specific, verify the relevant entry point, call chain, state changes, failure path, and asynchronous boundary from source.
3. Reduce the answer to a memorable backbone of roughly three to five stages, following actual execution order.
4. Write a complete oral script, not a loose collection of notes.
5. Check every technical term against its real responsibility and every causal statement against the code.
6. Add brief likely follow-ups and memory keywords only when they improve practice. Keep them shorter than the main script.

## Refining an existing answer

When the user corrects or critiques an answer:

1. Acknowledge the exact issue directly.
2. Re-check the disputed point against source when it is repository-specific.
3. Preserve the useful backbone and rewrite the full answer in the requested style.
4. Do not merely replace a word; fix any surrounding ordering or causality affected by the correction.
5. Treat the user's stable preferences as constraints for the rewrite: conversational, concise, source-accurate, and easy to memorize.

## Accuracy examples

- Do not relocate a check or state change to a different stage because that makes the explanation sound smoother. Follow the real execution order.
- Do not call work “fully asynchronous” merely because it uses a thread pool or message system. Verify whether the caller waits and where the asynchronous boundary actually begins.
- Do not merge several components into one vague claim. State which component controls traffic, preserves correctness, stores durable data, retries failures, or performs compensation.
- Do not claim strong consistency, exactly-once processing, high availability, or other guarantees unless the implementation and failure paths support that claim.
- Treat all examples as illustrations of reasoning. Never copy their architecture or terminology into an unrelated project.

## Final check

Before answering, confirm that the result:

- sounds natural when read aloud;
- can be memorized by following the chain rather than memorizing paragraphs;
- matches the current source and actual execution order;
- uses precise terms without becoming jargon-heavy;
- clearly marks limitations and future improvements;
- can survive at least two rounds of “why” or “what if it fails” follow-up.
