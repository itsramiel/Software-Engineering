---
name: writing-documentation
description: "Provides guidelines for writing technical text. Use whenever drafting or revising text read outside this chat, by anyone including the user later: anything posted, committed or saved to a file, or a draft of it shown in a reply. Load it even when another skill already gives rules for the text, as it adds to them."
---

This style guide provides editorial guidelines for writing clear and consistent technical documentation for an audience of software developers and other technical practitioners.

[Anthropomorphism](#anthropomorphism)\
[Future Features](#future-features)\
[Active Voice](#active-voice)\
[Avoid excessive claims](#avoid-excessive-claims)\
[Timeless documentation](#timeless-documentation)\
[Rewrite the passage a change affects](#rewrite-the-passage-a-change-affects)\
[Don't refer to the old text](#dont-refer-to-the-old-text)\
[One idea per paragraph](#one-idea-per-paragraph)

## Anthropomorphism

Don't attribute human qualities to software or hardware.

- Anthropomorphism is a category of figurative language, which is less precise and is often harder to understand and translate than direct language

Recommended: A Delimiter object specifies where to split a string.  
Not recommended: A Delimiter object tells the splitter where a string should be broken.

Recommended: The PC detects a new device.
Not recommended: The PC sees a new device.

## Future Features

Avoid documenting future features or products, even in innocuous ways.

## Active Voice

In general, use active voice instead of passive voice. Make clear who's performing the action.

In passive voice, it's easy to neglect to indicate who or what is performing a particular action. In this kind of construction, it's often hard for readers to figure out who's supposed to do something.

Recommended: Send a query to the service. The server sends an acknowledgment.
Not recommended: The service is queried, and an acknowledgment is sent.

**Exceptions**:
In certain cases, it's okay to use passive voice. For example, passive can be okay in the following instances:

- To emphasize an object over an action.

Recommended: The file is saved.

- To de-emphasize a subject or actor.

Recommended: Over 50 conflicts were found in the file.  
Not recommended: You created over 50 conflicts in the file.

- If your readers don't need to know who's responsible for the action.

Recommended: The database was purged in January.

## Avoid excessive claims

In documentation, don't make excessive claims. An excessive claim is an assertion in the documentation that does any of the following:

- Makes a statement about performance or cost that isn't easily verifiable with data that's available to the reader.
- Makes a statement about security that would be invalidated by a security incident.
- Makes a statement that might be interpreted as subjective or even disparaging, especially about third-party products.
- When you're assessing whether some text makes an excessive claim, take into account not just what's true today about a product's performance, cost, security, or functionality, but what might be true in the future.

Consider the following guidelines:

- When you describe products, avoid superlatives like best, simplest, fastest, never, and always. Similarly, be careful about words like ensure and guarantee and use them only when something can truly be ensured or guaranteed.
- If you make specific performance claims—how fast a product is, how much storage it requires, and so on—make sure that you reference the source of your information.
- If documentation claims that a product is secure, the documentation is invalid (and not credible) if someone succeeds in compromising the product. It's safer to suggest that a feature "helps with security" or "is designed for security" because those statements are true even if a security incident occurs.
- A statement that you make about a competitive product might be untrue if you misinterpret how the product works, or later if the other company comes out with a new release.
- The safest approach is always to write factually and objectively, limiting what you say to verifiable information that will be true over the lifespan of your documentation.

Recommended: Our product distributes datasets and computation in memory across a cluster, and therefore it can be faster for this scenario than ExampleCorporation's product. For more information, see Performance comparison.  
Not recommended: Our product is faster than ExampleCorp's product.

Recommended: Using our security product is part of an overall strategy that helps prevent account takeovers from phishing attacks.  
Not recommended: Our security product prevents account takeovers from phishing attacks.

## Timeless documentation

Timeless documentation is documentation that avoids words and phrases that anchor the documentation to a point in time or assume knowledge of prior or future products and features. In general, document the current version of a product or feature.

Timeless documentation is especially important for technical documents that might be read a long time after they are written. Words like now, new, and currently can render such documentation inaccurate, outdated, or unmeaningful. In contrast, timeless documentation focuses on how the product works right now—not on how it has changed from previous versions, and not how it might change in the future.

Recommended: These subcommands let you interact with HTTP load balancing.\
Not Recommended: These new subcommands let you interact with HTTP load balancing.

Recommended: The following command-line options aren't supported:\
Not Recommended: The following command-line options aren't currently supported:

Recommended: The emulator supports the following filters:\
Not Recommended: The emulator now supports the following filters:

## Rewrite the passage a change affects

A revised text reads as if it was written in one go, with the change known from the start. The change decides what the text says. It is not a piece of text to insert.

Compare the change with the points the text already makes, then choose how far to edit:

- **Edit in place** when the change corrects a detail or adds a point that stands alone.
- **Rewrite the passage** when the change alters, limits, overlaps or contradicts an existing point. Take the smallest passage that holds every affected point: a paragraph, a section, or the whole document when its main idea changes. Write it again from its points and the change, with a fresh choice of order, paragraphs and sentences.

Then read the rest of the document. Fix every statement, example, heading and summary that the change makes wrong or redundant.

A rewrite keeps the meaning. Points can move, merge or take new words. The rewrite is done when the new passage holds every point of the old passage and of the change, except the points the change removes or replaces, and adds no others.

For example, take this passage:

> The client retries a failed request up to three times. It waits one second between attempts. If the last attempt fails, it returns the error to the caller.

The change: the client retries only requests that are safe to repeat, such as `GET`.

Recommended:

> The client retries a failed request only if the request is safe to repeat, such as a `GET`. It tries up to three more times, one second apart, and returns the error to the caller if the last attempt fails. For any other request, it returns the error at once.

Not recommended:

> The client retries a failed request up to three times. It waits one second between attempts. If the last attempt fails, it returns the error to the caller. Only requests that are safe to repeat, such as `GET`, are retried. Other requests return the error at once.

Both versions are accurate. In the second, the first sentence covers every request until the fourth one limits it.

## Don't refer to the old text

When you correct documentation, write the new text as if it had always said that. The reader sees only the current version. They don't know what the old text claimed, and they don't need to.

- Don't tell the story of the change, such as "it used to" or "before, it said". See [Timeless documentation](#timeless-documentation).
- Don't deny a claim the old text made. State what is true.
- Drop words that only make sense next to the old text, such as just, actually, in fact, and no longer.
- State a negative only when a reader who never saw the old text would likely assume the wrong thing. Test: would the sentence help a reader who never saw the old version? If no, cut it.

This applies to text that describes how things are. Text that describes a change, such as a commit message or a PR description, can name the old text.

Recommended: The cache keeps responses for five minutes.\
Not recommended: The cache keeps responses for five minutes, not an hour.

Recommended: The function returns the first match.\
Not recommended: The function actually returns the first match.

Recommended: `save()` doesn't write to disk. Call `sync()` before the process exits.\
Not recommended: `save()` no longer writes to disk.

## One idea per paragraph

Give each paragraph one controlling idea. Every sentence in the paragraph supports that idea. When a sentence starts a new point, start a new paragraph. A paragraph that mixes ideas hides where one point ends and the next begins.

Open the paragraph with a sentence that states its idea. Skip this when the paragraph is a single sentence, or when it continues the idea of the paragraph before it.

Recommended:

> The cache keeps responses for 5 minutes to keep load on the API low.
>
> Users may see stale data after an edit. To prevent this, every write clears its entry.
>
> `CACHE_TTL` sets the lifetime and also controls the background refresh.

Not recommended:

> The cache stores responses for 5 minutes, which keeps load on the API low, though this means users may see stale data after an edit, so we clear the entry on every write, and the TTL can be changed through `CACHE_TTL`, which also controls the background refresh.
