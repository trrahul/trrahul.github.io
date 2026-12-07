---
layout: post-cogitator
title: "Finding events in large narratives with LLMs, Part 1"
description: "Asking a language model what happened in novels I've read."
date: 2026-09-15 08:00:00 +0530
categories: [40K, Programming]
tags: [rag, python, llm]
collection_id: cogitator
mermaid: true
---

I was reading [*Betrayer*](https://www.goodreads.com/book/show/13632835) when I found myself trying to remember parts of [*Prospero Burns*](https://www.goodreads.com/book/show/6109704-prospero-burns) involving Magnus. I had already read the book, but I couldn't quite remember what he had said or how he had felt about what was happening. There were other things I wanted to go back and read as well. One of them was the exchange between the Emperor and Magnus at Nikaea.

The Council of Nikaea is an event in the Horus Heresy where the use of psychic powers within the Space Marine Legions is brought into question. Several novels deal with the event and its consequences, and each tells the story from the perspective of different characters. Some of the things that happen in one book become easier to understand after reading another. I wanted to bring together the accounts from the books I had read and see how much of the event I could reconstruct from them.

Normally, I would look something like this up on [Lexicanum](https://wh40k.lexicanum.com/wiki/Main_Page). The problem with doing that is that the people who write the wiki articles may have read books that I haven't. An explanation of why a character did something might include information that was only revealed thirty books later. Even if the article doesn't explicitly tell me what happens in those books, it might change how I interpret the ones I have read.

I wanted something that would let me ask questions about my own collection of books and find the passages I was trying to remember. I was also interested in whether a language model could help me bring together information from several novels, provided I could see where it had obtained that information. I started working on this in May and eventually called the project Cogitator.

## The initial implementation

I extracted the text from the EPUBs, retaining information about the book and chapter from which each passage came. The embedding model I started with was [`BAAI/bge-small-en-v1.5`](https://huggingface.co/BAAI/bge-small-en-v1.5), and since it could only process 512 tokens at a time, I divided the chapters into passages of around 500 tokens with an overlap of about 50.

I also wanted to retain some form of keyword search. Depending on what I remembered about a scene, I might be able to name the characters involved, remember a few words from their conversation, or just describe what was happening in my own words. I built a [BM25](https://en.wikipedia.org/wiki/Okapi_BM25) index alongside the embeddings and combined the results from both using [Reciprocal Rank Fusion](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf), with a constant of 60. Both indexes and the embedding model ran locally, while I experimented with language models from Anthropic and Google.

Rather than performing a single search with the question I had asked and passing the results to the language model, I gave the model access to the search itself. I was curious to see what it would do if, while reading a passage, it came across a reference to something that happened in another novel. It might be able to find an account of that event and bring back something that would help explain the passage it had been reading.

### Searching passages and chapters

There are occasions when I don't understand the significance of a conversation until I get to the end of the chapter. If I were to take that conversation out of the chapter and embed it separately, there might be very little in the passage to suggest why it is relevant to a question about something that happens later. I began to wonder whether I would have more luck with some of my questions if I could search the chapters themselves.

I already had a BM25 index for chapters, but the embedding model I was using couldn't process that much text. I switched to [`Alibaba-NLP/gte-modernbert-base`](https://huggingface.co/Alibaba-NLP/gte-modernbert-base), which has an input window of 8,192 tokens, and built another set of embeddings at the chapter level. I kept the smaller passages because there were things I could find with them that I might have difficulty finding through chapter search. A conversation I wanted to remember might occupy only a page or two in a chapter dealing with several other events, and an embedding representing the entire chapter might not be particularly useful for finding that conversation.

Generating the chapter embeddings for the Horus Heresy collection initially took more than an hour on my RTX 4070 Super. ModernBERT supports [FlashAttention 2](https://github.com/Dao-AILab/flash-attention), which reduces the amount of data moved between different levels of GPU memory during attention computation, but getting it to work on Windows took me some time. I ran into compatibility problems between PyTorch, CUDA, MSVC and NVIDIA's CUTLASS templates while trying to compile it. I eventually settled on PyTorch 2.9 with CUDA 12.8, for which a compatible precompiled Windows wheel was available.

I also made a change to the way I grouped chapters into batches. Since the chapters varied considerably in length, I was doing more computation on padding than necessary. Sorting the chapters by length before batching them reduced this, and with both changes, generating the chapter embeddings took around three to five minutes. There were still some chapters that exceeded the model's 8,192-token input limit, meaning their trailing portions didn't contribute to the dense embeddings. Those parts remained searchable through BM25 and the individual passage index, but I haven't experimented with splitting the longer chapters into smaller sections yet.

I made both kinds of search available to the language model:

| Tool | What it searches or retrieves |
| --- | --- |
| `search_books` | Searches individual passages using BM25 and dense retrieval. |
| `search_chapters` | Searches at the chapter level using BM25 and, where available, chapter embeddings. |
| `read_book_chunk` | Retrieves the complete text of a passage identified by either search. |

I didn't want a chapter search to return several chapters' worth of prose to the language model. Instead, the results included the identifiers of the passages belonging to each chapter, which the model could then read individually. This meant it could find a chapter dealing with an event, read some of the passages from it and make a more specific search based on what it had read. It could also begin with a passage and use chapter search to find other parts of the novels dealing with the same event.

### How the model investigates a question

When I ask Cogitator a question, the question goes to the language model along with a description of the tools it has available. The model formulates its own search queries based on what it thinks it needs to establish. If I ask whether Chaos wanted Magnus to warn the Emperor, for instance, it might decide to look for conversations involving Magnus and Tzeentch or accounts of what happened when Magnus attempted to reach Terra.

A passage search returns snippets from the novels along with their identifiers, book titles and chapters. These results are added to the conversation with the model, which can decide whether to read any of the passages in full or make another search. If it finds a conversation involving a character who witnessed the event I am asking about, it can look for other accounts involving that character. The original question remains available to the model throughout this process, and the application allows the investigation to continue until the model submits an answer or reaches the configured iteration limit.

Since I retained the book title, author and chapter when extracting the text from the EPUBs, the model didn't need to provide that information itself when citing a passage. It only needed to identify the passage and the quotation it was using. The application could look up the original metadata and construct the references.

## Getting the model to cite its sources

My initial approach was to ask for citations in the system prompt. I gave the model the identifier of every passage it read and asked it to include those identifiers alongside the claims it made about the books. I went through several revisions of the prompt, first asking it to cite every claim and then explaining what a quotation needed to establish for it to be used as a citation.

What I hadn't expected was that the model would sometimes remove citations while trying to improve the readability of its answer. Even after adding instructions specifically telling it to retain them, I had an instance where it removed every citation. Since the application already had the information it needed to construct the references, I began experimenting with ways of getting the model to provide its claims and their supporting quotations separately.

### Gathering evidence before answering

The first approach, which I called `decoupled`, separated the process of gathering evidence from that of writing the answer. While searching the novels, the model could submit quotations through a tool called `submit_evidence`, along with the passage identifier and an explanation of what it thought each quotation established. I thought this might give the model some freedom to investigate the question without having to decide too early what its answer was going to be. Once it finished searching, a separate generation step would attempt to bring together the information it had gathered and answer the original question.

### Submitting claims with their evidence

In the other approach, which I called `structured`, the model could formulate its answer while investigating the question. When it was ready to answer, however, it had to call a tool named `submit_answer` and provide each of its claims along with the passage identifier, a quotation from the passage and an explanation of how the quotation supported the claim.

This gave me a way of checking whether a passage had actually been retrieved and whether the quotation occurred in it before including the claim in the answer. The application could also construct the references without asking the model to rewrite the answer with citations in it.

## Did Chaos want Magnus to warn the Emperor?

Magnus had discovered what Horus was doing and wanted to warn the Emperor about it. What I was wondering was whether delivering the warning was itself something Chaos had intended for Magnus to do. I ran both answer modes as part of the same evaluation, using `gemini-flash-lite-latest` with only the Horus Heresy novels available for retrieval. By this point, the application supported both passage and chapter searches, and I had also started experimenting with extracting character names from the novels.

### The decoupled run

The model began with the following search:

`search_books("Magnus psychic warning Emperor Horus treachery Tzeentch intent")`

I hadn't mentioned Tzeentch in my question, nor had I mentioned Horus's betrayal. The model added those to the search based on its understanding of what I was asking. The retriever itself didn't know what my original question was; it was simply looking for passages that matched the query it received from the model. The search returned eight passages from eight different books, three of which I've included below, with some of the metadata omitted and the snippets shortened.

```json
[
    {
        "book_title": "A Thousand Sons",
        "chapter": "   Twenty-Five",
        "kind": "narrative",
        "snippet": "‘There can be no other way, my son,’ said Magnus. ‘We talked about this before.’"
    },
    {
        "book_title": "Eye of Terra",
        "chapter": "Spine 3: HH-Content-4",
        "kind": "narrative",
        "snippet": "~ DRAMATIS PERSONAE ~ The Primarchs Lorgar Aurelian , Primarch of the Word Bearers Fulgrim , Primarch of the Emperor’s Children"
    },
    {
        "book_title": "Betrayer",
        "chapter": "    One",
        "kind": "narrative",
        "snippet": "Magnus gave a low, rumbling chuckle. ‘Am I to assume Angron does not offer the brotherly companionship you’d hoped for?’"
    }
]
```

The rather strange chapter name in the result from [*Eye of Terra*](https://www.goodreads.com/book/show/28956068-eye-of-terra) comes from a problem I encountered while extracting text from some of the Black Library anthologies and short stories. Their tables of contents pointed to title pages, while the actual stories were in other files inside the EPUBs. I recovered the prose by following the EPUB spine, although I couldn't always recover the chapter names. In doing so, I also ended up classifying some of the cast lists as narrative text. Given how many character names these lists contain, it isn't surprising that they appear in searches involving several primarchs. I wanted to retain the lists because they might be useful when looking for information about characters, but I didn't want them competing with the prose when searching for accounts of an event.

The result from *Betrayer* made me reconsider something I had done in the retrieval implementation. Since I wanted to find accounts of events from different novels, I made the retriever select the highest-ranked passage from each book before returning additional passages from the same book. My thinking was that if I asked about Nikaea, I might learn more from reading accounts in four different novels than from reading eight passages from [*A Thousand Sons*](https://www.goodreads.com/book/show/6465063-a-thousand-sons). Looking at the results for the Magnus question, however, I would have preferred to read what happened before and after the conversation in *A Thousand Sons* rather than read about Magnus discussing Angron with Lorgar.

Before changing this, I would like to try it with a collection of questions for which I already know where the relevant passages are. I might find that favouring results from different books works well for some of the questions I want to ask and gets in the way of others. Having the references beforehand would also allow me to compare retrieval results without having to rely on the quality of the answer the language model eventually produces.

### Looking for more of the chapter

Having received the snippets from the first search, the model called `search_chapters("Magnus psychic project webway barrier Tzeentch manipulation")`. The first three results were:

| Book | Chapter | Number of passages |
| --- | --- | ---: |
| [*Echoes of Eternity*](https://www.goodreads.com/book/show/60484063) | Thirty | 9 |
| *A Thousand Sons* | Twenty-Five | 20 |
| *Echoes of Eternity* | Thirty-four | 20 |

The model had now found Chapter Twenty-Five of *A Thousand Sons* through both kinds of search and had the identifiers of all twenty passages belonging to that chapter. It went back to the first result from its original search and requested the complete passage using `read_book_chunk`. The following is an excerpt from the record returned by the tool, with the text shortened.

```json
{
    "chunk_id": "thh-graham-mcneill-a-thousand-sons-all-is-dust-twenty-five-2",
    "book_title": "A Thousand Sons",
    "author": "Graham McNeill",
    "chapter": "   Twenty-Five",
    "kind": "narrative",
    "text": "For my father to believe me I must speak to him directly."
}
```

The passage contains a conversation between Magnus and Ahriman about the manner in which they intend to warn the Emperor. Ahriman is concerned about using powers they have been forbidden to use and asks Magnus, "Why should he trust any warning sent by such means?" Magnus seems more concerned about the warning losing its significance if the message has to pass through several people before reaching the Emperor. What I find interesting about this conversation is that Ahriman raises a question which Magnus doesn't really address. Magnus explains why he believes he must communicate with the Emperor himself, but that doesn't do much to answer Ahriman's concern about the means by which he intends to do it.

The model continued looking for material involving Tzeentch, this time calling `search_chapters("Tzeentch laughter webway breach Magnus warning Emperor")`. The first three results were now:

| Book | Chapter | Number of passages |
| --- | --- | ---: |
| *Echoes of Eternity* | Ten | 11 |
| *A Thousand Sons* | Twenty-Five | 20 |
| [*The End and the Death: Volume III*](https://www.goodreads.com/book/show/199239938-the-end-and-the-death) | 9:xxi | 20 |

Despite finding Chapter Twenty-Five twice, the model didn't go on to read another passage from it, nor did it read any passages from the other chapters it found. It began submitting evidence using the conversation between Magnus and Ahriman, selecting quotations from the passage and explaining what it believed each quotation established. Here is one of the items it passed to `submit_evidence`:

```json
{
    "chunk_id": "thh-graham-mcneill-a-thousand-sons-all-is-dust-twenty-five-2",
    "quote": "For my father to believe me I must speak to him directly. He must bear witness to the acuity of my visions.",
    "supports": "Magnus believed a direct psychic communication was necessary to ensure the Emperor trusted the warning."
}
```

The interpretation of the quotation was reasonable, but it explained Magnus's intentions rather than those of Chaos. The model submitted evidence twice, using much the same material from the same passage on both occasions. There isn't a separate response to either submission in the trace, so I can't tell what prompted it to make the second attempt. After six iterations, the application returned the following:

```jsonl
{"event":"answer","text":"Unclear.","iterations":6,"model":"gemini-flash-lite-latest"}
{"event":"sources","sources":[]}
```

I was disappointed with the answer because, while looking through the trace, I could see that the application had found a conversation I would have liked to read again. I didn't mind that it couldn't establish whether Chaos wanted Magnus to deliver the warning. If I had been going through the novel myself and had come across the conversation between Magnus and Ahriman, I would probably have spent some time reading the surrounding pages before continuing my search.

There are occasions when doing this reminds me of something else I had forgotten, and I end up looking for something different from what I had originally set out to find. I would like to be able to do a bit of that with Cogitator as well. Even if it can't answer my question, I would like to see some of what it found while investigating it, along with an explanation of why the passages weren't sufficient to arrive at an answer.

### The structured run

In the other run, the model began by calling `search_books("Magnus warning Emperor Tzeentch plan")`. The first three results came from [*The Crimson King*](https://www.goodreads.com/book/show/35289178-the-crimson-king), *Echoes of Eternity* and [*False Gods*](https://www.goodreads.com/book/show/381817.False_Gods). A passage from Chapter Twenty-Five of *A Thousand Sons* appeared seventh, just after this result:

```json
{
    "chunk_id": "rollup-tzeentch",
    "book_title": "(entity rollup)",
    "chapter": "Tzeentch",
    "kind": "entity_rollup",
    "snippet": "# Tzeentch Appearances: - Aurelian: Ten (1 chunks) - Ruinstorm: Sixteen (2 chunks) - The Lost and the Damned: Twenty-Six (1 chunks)"
}
```

I was experimenting with building an index of character appearances because I often remember who was present in a scene more readily than I remember what was said. The generated entry for Tzeentch lists some of the chapters in which the name was found. I was hoping to use this information to move between scenes involving the same characters, without having to come up with another search based on the contents of each passage.

Like the cast list from *Eye of Terra*, this is material I want the model to use when looking for something to read. I later came across an answer in which the model quoted one of these generated entries. The quotation passed the checks because it was present in the indexed text and was considered relevant to the claim, even though the text was generated by my indexing process. I eventually excluded the character entries from ordinary passage search, made them available through a separate character lookup tool and changed the citation validation to prevent them from being cited as passages from the novels.

The model followed its passage search with `search_chapters("Magnus warning Emperor webway breach Tzeentch")`, which returned the following chapters:

| Rank | Book | Chapter | Number of passages |
| ---: | --- | --- | ---: |
| 1 | [*Fury of Magnus*](https://www.goodreads.com/book/show/54303504-fury-of-magnus) | Six | 12 |
| 2 | *Echoes of Eternity* | Ten | 11 |
| 3 | [*Magnus the Red: Master of Prospero*](https://www.goodreads.com/book/show/30753541-magnus-the-red) | Nine | 17 |
| 4 | *Eye of Terra* | Spine 3: HH-Content-4 | 1 |
| 5 | *Echoes of Eternity* | Thirty-four | 20 |
| 6 | *A Thousand Sons* | Twenty-Five | 20 |

As in the decoupled run, the model returned to one of its original passage results after searching the chapters. This time, however, it read passage eighteen rather than passage two. The conversation in this passage takes place much later in the chapter, when Magnus is speaking to the entity with which he made a bargain to save his sons. The entity confronts him about the debt he incurred in making that bargain.

The model submitted two claims through `submit_answer`, both citing the passage it had just read. The following is the first of those claims:

```json
{
    "chunk_id": "thh-graham-mcneill-a-thousand-sons-all-is-dust-twenty-five-18",
    "because": "The entity in the warp provides the warning to Magnus to provoke him into using his powers, which leads directly to the destruction of the webway.",
    "prose": "The powers of Chaos orchestrated Magnus's warning to the Emperor by manipulating his desperation and showing him a vision of Horus's treachery to provoke his intervention.",
    "quote": "Look into the warp and hunt for your nemesis. He and his savage dogs of war are already on their way."
}
```

The application used the passage identifier to look up the source and assign it a citation number. Since both claims cited the same passage, they received the same number, although each retained its own quotation. This was the final answer produced by the structured run:

> The powers of Chaos orchestrated Magnus's warning to the Emperor by manipulating his desperation and showing him a vision of Horus's treachery to provoke his intervention [1: "Look into the warp and hunt for your nemesis. He and his savage dogs of war are already on their way."]. By guiding him toward the "slender corridor of stillness," the entities ensured Magnus would reach out through the warp to Terra, thereby destroying the protective wards of the Golden Throne [1: "He closed upon their life-force and saw the form his doom would take."].


## Reading the cited passage

I knew enough about the story to find the explanation plausible. I knew that Chaos had manipulated Magnus and that his attempt to warn the Emperor had disastrous consequences. If I hadn't looked at the cited passage, I might have assumed that the quotation came from a conversation I had forgotten about. But by the time this conversation takes place, Magnus has already attempted to warn the Emperor and destroyed the wards protecting the Webway. The enemy the entity is telling him to look for is Leman Russ, who is on his way to Prospero with the Space Wolves.

Both claims in the answer have much the same problem. The model has taken a conversation that occurs after the warning and interpreted it as something that led to the warning. Magnus is looking for the approaching fleet in the second quotation, but the model has interpreted what he is doing as part of his earlier journey to Terra. When I started working on citations, I was mainly concerned with whether the model might invent a quotation or cite a passage it hadn't actually read. Neither of those things happened here, and I could have checked both quotations against the original text without finding anything wrong with them.

I eventually introduced another language model to examine each claim alongside its quotation, the original question and the explanation of why the quotation was chosen. I wanted to see whether a model that hadn't been involved in producing the answer would notice that the quotation didn't support what was being said about it. It could return one of three verdicts, `supports`, `tangential` or `contradicts`, which allowed the application to decide whether to accept the claim or ask the model to look for more evidence.

I wouldn't necessarily expect the second model to recognise that the entity was referring to Russ. It might, however, recognise that there is nothing in the quotation about Horus's betrayal. I was also beginning to wonder how much of the surrounding chapter I would need to give either model before expecting it to interpret the conversation correctly.

What I find interesting about the two runs is that they found passages from either end of the same chapter. In the decoupled run, the model read a conversation that took place before Magnus delivered the warning, while in the structured run it read one that took place afterwards. Both runs found the chapter itself through `search_chapters`, and both could have read the intervening passages, but neither did. In the second run, the model seems to have interpreted what was happening towards the end of the chapter based on what it already knew about the events that had taken place earlier.

I wonder what would have happened if the model had read the entire chapter before attempting to answer. There are only twenty passages in it, so this is something I could experiment with without making any changes to the retrieval implementation. I could also try giving the model the preceding and following passages whenever it reads one. It would be interesting to see whether having some of the surrounding text is sufficient for the model to recognise who the entity is referring to, or whether it needs to read much more of the chapter to understand what is happening.

| Stage              | Decoupled                                                      | Structured                                               |
| ------------------ | -------------------------------------------------------------- | -------------------------------------------------------- |
| Original question  | Did Chaos want Magnus to warn the Emperor?                     | Same question                                            |
| Query formulation  | Magnus psychic warning Emperor Horus treachery Tzeentch intent | Magnus warning Emperor Tzeentch plan                     |
| Passage search     | 8 results                                                      | 8 results                                                |
| Chapter search     | 2 searches                                                     | 1 search                                                 |
| Passage selected   | *A Thousand Sons*, Chapter 25, chunk 2                         | *A Thousand Sons*, Chapter 25, chunk 18                  |
| Evidence submitted | Quotations explaining Magnus's intentions                      | Quotations interpreted as evidence of Chaos's intentions |
| Answer generation  | Separate synthesis step                                        | Directly from submitted claims                           |
| Final answer       | "Unclear."                                                     | Affirmative                                              |
| Citations          | None                                                           | One passage with two quotations                          |



## Searching the books I haven't read yet

While looking through the results of these runs, I noticed how often *Echoes of Eternity* appeared in the chapter searches. I haven't reached that book yet, and I resisted the temptation to look at the passages it found. Although I had added a `books_only` mode to keep the model from consulting Lexicanum, I hadn't given the application any information about where I was in my reading. I could restrict it to the Horus Heresy novels, but not to the books I had actually finished.

I'd like to be able to add another book to the searchable collection as I finish reading it. There are quite a few things I've wondered about while reading the Horus Heresy, and it would be nice to come back to some of those questions after reading another ten or fifteen novels and see what I make of them then.
