---
layout: post-cogitator
title: "Finding character interactions across books with LLMs, Part 2"
description: "Building a character index over 1,496 novels to find every scene two characters share."
date: 2026-10-15 08:00:00 +0530
categories: [40K, Programming]
tags: [rag, python, llm]
collection_id: cogitator
mermaid: true
---

When I got to the part in [*Betrayer*](https://www.goodreads.com/book/show/13632835) where Argel Tal <span class="cog-redact" tabindex="0">meets his fate beneath an angel with great wings</span>, I was heartbroken. I wanted to go back to the earlier books and find some of the conversations Khârn had with him. I find that conversations between characters I've grown fond of often take on a different meaning when I return to them, knowing what eventually becomes of those characters.

<div class="cog-panels" style="--cog-panel-cols: 980fr 896fr" markdown="1">
![Argel Tal in crimson Word Bearers armour and Khârn in white World Eaters armour sit talking among ruins by candlelight, a city burning behind them at sunset](/assets/img/cogitator/argel-tal-kharn-conversation.jpg){: w="1881" h="435" }
![Seen from behind, the two stand side by side on a ridge above a battlefield, looking towards a distant citadel under storm clouds](/assets/img/cogitator/argel-tal-kharn-battlefield.jpg){: w="980" h="396" }
![Close view of the two in profile, both looking up at the sky, their shoulder plates marked XVII and XII](/assets/img/cogitator/argel-tal-kharn-portrait.jpg){: w="896" h="396" }
</div>

I had already started working on the retrieval implementation I described in the [previous post](/posts/finding-events-in-large-narratives-with-llms-part-1/), and this got me thinking about another way of searching the novels. In this particular instance, I wasn't looking for a conversation about anything specific. I simply wanted to find the occasions on which Khârn and Argel Tal had spoken to each other. If I could identify the characters mentioned in each passage, I could use that information to find scenes involving the same people across several books, and perhaps put together a list of the books and chapters in which each character appears. Much of this information about the characters and their relationships is already available on [Lexicanum](https://wh40k.lexicanum.com/wiki/Main_Page), but I was curious to see how much of it I could recover from the novels themselves.

## Identifying the characters

I started with [spaCy](https://spacy.io/)'s [`en_core_web_lg`](https://spacy.io/models/en#en_core_web_lg) model and ran its named entity recognition over the passages I had extracted from the EPUBs, collecting the entities it classified as `PERSON`. Apart from missing invented names such as Argel Tal and Heoroth Longfang, the model was identifying things like Space Marine, Battlefleet Pacificus and Codex Astartes as people. There were also names that contained words which didn't belong to them. The passage from [*A Thousand Sons*](https://www.goodreads.com/book/show/6465063-a-thousand-sons) that the model retrieved in the previous post contained the following list of entities:

```json
{
    "entities": [
        "Magnus the Red",
        "Only Ahriman",
        "Horus",
        "Ahriman"
    ]
}
```

I encountered variations of this throughout the collection, with names such as `With Pasanius` and `Behind Egil` finding their way into the results. I initially tried addressing some of these problems using regular expressions, but the list of expressions I needed to account for kept growing. Since I was already using spaCy to identify the names, I thought I might as well make use of some of the other information it produced. In addition to identifying a span of text as a person, spaCy assigns a part-of-speech tag to each token in that span. I could remove words from the beginning of a span that weren't tagged as proper nouns (`PROPN`) and check whether the remaining tokens were proper nouns.

I also wanted to distinguish between titles and institutional terms. If the model identified someone as Captain Argel Tal, I wanted to retain Argel Tal, whereas something like Space Marine needed to be rejected altogether. I ended up maintaining two collections of words and phrases, one containing titles that could be removed from names, such as Lord, Lady, Captain and Castellan, and another containing institutional terms that would cause the entire candidate to be rejected.

Some ordinary English words, such as Blessing and Crusade, were still being classified as people. I thought their frequency in ordinary English might help distinguish them from the invented names in the novels, so I used the word-frequency dictionary available through [`pyspellchecker`](https://github.com/barrust/pyspellchecker) and applied a threshold of 200 to single-word candidates. Names such as Uriel and Abaddon fell below the threshold, while Blessing and Crusade were above it. Completely invented names would often be absent from the dictionary altogether. There is nothing preventing an author from giving a character a name that happens to be a common English word, so this approach has its limitations, but it helped remove some of the recurring errors I was seeing.

I encountered a related problem while working on spell correction for the Lexicanum search, where Argel was being corrected to Angel. Here, the absence of a name from the English dictionary was causing a perfectly valid search query to be altered. I changed the implementation to check the vocabulary of the indexed material before attempting to correct a word.

### Using the Dramatis Personae

The more difficult problem was finding names that spaCy hadn't recognised in the first place. Many of the Horus Heresy novels begin with a *Dramatis Personae*, where the author lists the characters and provides a little information about their roles. In the previous post, a search for information about Magnus's warning to the Emperor returned a cast list from [*Eye of Terra*](https://www.goodreads.com/book/show/28956068-eye-of-terra). It was of little use in answering that question, but it contained exactly the sort of information I needed here.

I used these lists to seed the collection of names, retaining the accompanying descriptions wherever I could extract them, and added the names discovered by spaCy provided they occurred at least three times in its results. The collection produced by this process is what I refer to in the implementation as the gazetteer. Once I had it, I could search the novels for occurrences of those names rather than depend on spaCy to recognise each individual occurrence.

### Dealing with different forms of a name

A character might be introduced using their full name and subsequently be referred to by their surname for most of the novel. If spaCy frequently identified Loken as a person but didn't consistently recognise Garviel Loken, I would end up with Loken in the gazetteer without necessarily having his full name. I added another pass through the novels which looked for occurrences of single-word names already in the gazetteer and examined the word immediately preceding them. If I encountered Garviel before Loken on several occasions, I could add Garviel Loken as another candidate. This brought back some of the problems I was trying to get rid of, since a capitalised word preceding a surname isn't necessarily a first name. I had to exclude words such as Another and Nevertheless from the candidates produced by this pass.

Once I had the different forms of a character's name, I still needed to associate them with each other. In [*Prospero Burns*](https://www.goodreads.com/book/show/6109704-prospero-burns), for instance, I can reasonably associate Hawser with Kasper Hawser, but I would be less comfortable making that association throughout a collection of more than a thousand novels, where another character might have the same surname. I decided to do this on a per-book basis, looking at the multi-word names that actually occurred in each book. If a name component belonged to only one of those multi-word names, I could treat it as an alias within that book. This doesn't help with characters who are known by entirely different names or with passages where a character is referred to only by pronouns, but it allowed me to associate passages referring to Hawser and passages referring to Kasper Hawser with the same character.

## Searching the novels for occurrences of the names

The implementation became more interesting when I expanded the collection beyond the Horus Heresy novels. By the time I was processing the larger Warhammer 40,000 collection, I had around 215,000 passages and a gazetteer containing approximately 30,000 names. My original implementation used a regular expression containing the names as alternatives and compiled it separately for each book because the names and aliases available within a book could differ. Compiling the expression took around four seconds per book, and with 1,496 books to process, I was spending most of the time preparing the regular expressions rather than searching the books.

I replaced this with [FlashText](https://github.com/vi3k6i5/flashtext), which uses a trie-based approach derived from the [Aho–Corasick string-matching algorithm](https://en.wikipedia.org/wiki/Aho%E2%80%93Corasick_algorithm). I could construct a matcher containing the entire gazetteer once and use it to determine which names occurred in each book, then construct a smaller matcher containing the names and aliases relevant to that particular book. I also used FlashText for the earlier pass that looked for full names based on known surnames. Instead of using a regular expression containing every known surname, I could find occurrences of those surnames and use a small regular expression to examine the text immediately preceding each match. The time taken to add the character information to the passages went from around 99 minutes to 78 seconds for the Warhammer 40,000 collection.

### Caching the intermediate results

The improvement in name matching didn't address another operation that had become inconvenient while I was experimenting with the filtering rules. Running spaCy over the larger collection took around twenty to thirty minutes, even on the GPU, and much of the work I was doing involved examining the names it identified and changing the rules used to accept or reject them. Since those changes didn't affect what spaCy itself produced, I changed the implementation to retain the original entity spans along with the text and part-of-speech tag of each token.

The cache for the Warhammer 40,000 collection was around 100 MB, and according to my notes, reapplying the filters to the cached results took about a second. The subsequent stages of the character extraction process still had to run, but it became considerably easier to experiment with the filtering rules. Whenever I came across another name that shouldn't have been in the gazetteer, I could change the rules and examine the results without spending another half an hour running spaCy.

## Using character information in the embeddings

Having obtained a list of names for each passage, I thought it might also be useful to include that information when generating the embeddings. A character's full name might appear only once in a passage, with the author subsequently referring to them by their surname, a title or a pronoun. The information I had extracted could help the embedding model associate the passage more strongly with the people mentioned in it, particularly when the extracted names had been resolved to their full forms.

I started prepending the book title, chapter and character names to the text before passing it to the embedding model.

```python
def _embed_input(r: dict) -> str:
    title = r.get("book_title", "")
    chapter = r.get("chapter", "") or ""
    ents = r.get("entities", []) or []
    ent_line = f"Featured: {', '.join(ents)}\n" if ents else ""
    head = f"{title} — {chapter}\n{ent_line}".rstrip() + "\n\n"
    return head + r["text"]
```

I did something similar for chapter embeddings, using the names collected from the passages belonging to each chapter. The additional text was used only as input to the embedding model. I kept the original prose unchanged in the index so that when the language model requested a passage or cited something from it, I could still present the text as it appeared in the novel. I haven't evaluated the difference in retrieval quality with and without this additional information yet.

## Finding passages involving the same characters

The character information also gave me another way of finding connections between passages. If I found a conversation between Magnus and Lorgar in *Betrayer*, for instance, I might want to read about other occasions on which they met or discussed each other, even if the subjects of those conversations were entirely different. I used the [Jaccard similarity](https://en.wikipedia.org/wiki/Jaccard_index) between the sets of names associated with the passages to find these connections.

Here are the entities associated with two passages that appeared in some of my experiments, one from [*Aurelian*](https://www.goodreads.com/book/show/12998311-aurelian) and the other from Chapter Two of *Betrayer*:

```json
[
    {
        "book_title": "Aurelian",
        "entities": [
            "Lorgar",
            "Argel Tal",
            "Orfeo"
        ]
    },
    {
        "book_title": "Betrayer",
        "entities": [
            "Argel Tal",
            "Sometimes Khârn",
            "Word Bearer",
            "Vakrah Jal",
            "Lorgar"
        ]
    }
]
```

There are two names common to both lists, Lorgar and Argel Tal, and six distinct entries across them. Their Jaccard similarity is therefore 2/6, or approximately 0.33. I could have ranked the passages simply by the number of names they shared, but suppose I was reading a passage involving two characters and wanted to find other conversations between them. A passage mentioning those two characters alongside another twenty people would receive the same score as a passage involving just the two of them. By dividing the number of shared names by the total number of distinct names across both passages, I could give preference to passages that had more of their character lists in common.

There are still some problems with the names in this example. Orfeo is part of the name of a vessel, Sometimes Khârn contains an adverb, and Word Bearer refers to a member of the Legion rather than an individual character. Looking at the filtering code, I noticed that I had included Word Bearers in the list of institutional phrases but not its singular form. Sometimes was also absent from the list of words I excluded when discovering multi-word names. Removing Orfeo and Word Bearer and changing Sometimes Khârn to Khârn would increase the similarity between the passages from 2/6 to 2/4. What interested me about this was that the correctly identified names they shared remained the same, yet errors in the other names could affect which passages were selected as neighbours.

### Calculating the similarities

With around 215,000 passages in the larger collection, there were more than 23 billion distinct pairs of character sets to consider. I replaced the pairwise set comparisons in Python with a sparse matrix representation, where each row represents a passage and each column represents a name from the gazetteer. An entry contains 1 if the name occurs in the passage and 0 otherwise. Multiplying a row by the transpose of the matrix gives me the number of names that passage has in common with every other passage, from which I can calculate their Jaccard similarities.

A passage might contain only three or four names out of a collection of 30,000, so almost the entire matrix would consist of zeros. I used SciPy's [sparse matrix implementation](https://docs.scipy.org/doc/scipy/reference/sparse.html) and calculated the similarities one passage at a time to avoid keeping the scores for every pair of passages in memory.

```python
Mt = M.T.tocsr()

for i in range(N):
    if row_sums[i] == 0:
        neighbors[rows[i]["chunk_id"]] = []
        continue

    inter = np.asarray((M[i] @ Mt).todense()).ravel()
    inter[i] = 0

    union = row_sums + row_sums[i] - inter

    with np.errstate(divide="ignore", invalid="ignore"):
        jacc = np.where(union > 0, inter / union, 0.0)
```

For each passage, I retained up to five related passages from the same book and another three from other books. Building this map took around five minutes for the larger Warhammer 40,000 collection. I stored it alongside the search indexes and included the identifiers of the related passages in the results returned by `read_book_chunk`. If the language model came across an interesting conversation while investigating a question, it could now look at other passages involving some of the same characters without having to formulate a new search query.

## Keeping track of passages

As the collection grew, I ran into a problem with the way I was generating passage identifiers. I had been using the book, chapter name and a counter that started again with each chapter. This worked until I encountered novels that reused chapter titles. One of them contained three sections named *Imperial Voxcast*, which meant that passages from different parts of the novel could end up with identical identifiers. A search could find the correct passage, only for the application to return a different one when the model requested its contents.

I changed the counter to run across the entire book, but the ingestion script decided whether a book needed to be processed again by comparing the modification time of the EPUB with that of the extracted data. Since the EPUBs hadn't changed, the script skipped them despite the change I had made to the ingestion code, leaving approximately 11,600 duplicate identifiers in the previously generated data. I subsequently included the modification time of the ingestion code in the freshness check. The older Horus Heresy index still contained some of these duplicate identifiers when I last reviewed it, and needed to be rebuilt.

I encountered another variation of this problem with the generated character entries, which I used to keep track of the books and chapters in which each character appears. I was keeping the Horus Heresy and Warhammer 40,000 collections in separate indexes, but characters who appeared in both could end up with identical identifiers for their entries. A test checking the uniqueness of the identifiers across both collections found 738 such collisions. I changed the identifiers to include the collection they belonged to.

```
rollup-widowmaker

thh-rollup-widowmaker
w40k-rollup-widowmaker
```
What was interesting about this particular problem was that I didn't need to generate the embeddings again to fix it. Each row in the embedding array corresponded to a record at the same position in the metadata file, and the BM25 index worked with the same ordering. Neither depended on the passage identifier to associate its search results with the original text. As long as I changed only the identifiers and left the order of the records unchanged, the existing indexes would still point to the correct material. The rollups weren't included in the neighbour map either, so I could make the correction directly in the metadata instead of spending another thirty minutes rebuilding the indexes.

## Looking up a character

For characters associated with at least three passages, I generated an entry containing their name, whatever description I had obtained from the *Dramatis Personae*, and a list of their appearances. I referred to these entries as entity rollups in the implementation and made them available to the language model through a tool called `lookup_character`. The tool also returned identifiers for some of the passages associated with the character, giving the model a few places from which it could begin reading.

Among the questions I used while experimenting with the character lookup was a simple one:

> Who is Argel Tal?

Having read about him in [*The First Heretic*](https://www.goodreads.com/book/show/7922982-the-first-heretic) and *Betrayer*, I had some idea of the things I would expect an answer to contain. I tried the question with both the decoupled and structured approaches I described in the previous post, using `gemma4:latest` and `gemma4:31b-cloud`. I have four completed runs in my recordings and another which ended with an error from the model provider.

The runs began by calling `lookup_character("Argel Tal")`, which returned a generated entry listing his appearances in nine books. I've retained three of those books in the excerpt below.

```
# Argel Tal
Role: Captain, Seventh Assault Company

Appearances:
  - Aurelian: Five, Six, Seven, Twelve, Thirteen (12 chunks)
  - Betrayer: One, Two, Three, Four, Five, Six, Seven, Nine, Ten, Eleven, Twelve, Thirteen, Fourteen, Fifteen, Sixteen, Seventeen, Eighteen, Nineteen, Twenty, Twenty-One, Twenty-Two, Twenty-Three, Epilogue (126 chunks)
  - The First Heretic: Prologue, Two, Three, Four, Six, Seven, Eight, Nine, Eleven, Twelve, Thirteen, Fourteen, Fifteen, Sixteen, Seventeen, Eighteen, Nineteen, Twenty, Twenty-One, Twenty-Two, Twenty-Three, Twenty-Four, Twenty-Five, Twenty-Six, Twenty-Seven, Twenty-Eight, Twenty-Nine, Epilogue (309 chunks)
```

These were counts of indexed passages rather than distinct scenes, since the passages could overlap. Along with the rollup, the tool returned the identifiers of twelve sample passages that the model could read.

```json
{
    "rollup_chunk_id": "c-1",
    "character": "Argel Tal",
    "sample_chunk_ids": [
        "c-2", "c-3", "c-4", "c-5",
        "c-6", "c-7", "c-8", "c-9",
        "c-10", "c-11", "c-12", "c-13"
    ]
}
```

By this point, I had started using shorter identifiers for passages within the conversation with the language model. The original identifiers were often more than fifty characters long and were being repeated in search results, tool calls and evidence submissions. Since their contents meant very little to the model, I could replace them with shorter identifiers to reduce the number of tokens being used, while retaining a mapping to the originals for retrieving passages and constructing references.

### The decoupled run

After receiving the rollup, the model requested the first of the sample passages using `read_book_chunk("c-2")`. Here is the returned record, with the text shortened to the relevant paragraph:

```json
{
    "chunk_id": "c-2",
    "book_title": "Aurelian",
    "author": "Aaron Dembski-Bowden",
    "chapter": "   Five",
    "kind": "narrative",
    "entities": [
        "Lorgar",
        "Argel Tal",
        "Orfeo"
    ],
    "related_by_characters": [
        "c-8", "c-3", "c-7", "c-5",
        "c-6", "c-14", "c-15", "c-16"
    ],
    "text": "Lorgar recalled Argel Tal’s face: gaunt, almost vampiric in its skeletal ferocity, when the warrior had claimed his vessel had sailed the warp’s tides for half a year. To Lorgar and the rest of the fleet, the Orfeo’s Lament had been gone no longer than a few heartbeats."
}
```

At this point in *Aurelian*, Lorgar is travelling through a realm in the warp and has been walking for what seems to him to be more than seventy hours. Most of the passage concerns his surroundings and his attempts to make sense of the passage of time. It illustrates something that the character extraction cannot distinguish: Lorgar and Argel Tal are both mentioned, although Argel Tal isn't actually present in the scene. Lorgar is remembering an earlier conversation with him. It also explains why Orfeo appeared in the entity list, despite not being a character. If I were looking for conversations between Lorgar and Argel Tal, the passage might still interest me, but I wouldn't necessarily want it among the first results.

The model still had eleven unread sample passages from the character lookup. Reading `c-2` had also given it eight related passage identifiers, three of which weren't among the original samples. Instead of reading any of these or making another search, it began submitting evidence. One of the items in its first call to `submit_evidence` was:

```json
{
    "chunk_id": "c-2",
    "quote": "Captain, Seventh Assault Company",
    "supports": "The overall character lookup establishes his rank and unit: Captain of the Seventh Assault Company."
}
```

The quotation came from `c-1`, the generated character entry, rather than `c-2`, the passage from *Aurelian*. The model subsequently made another submission using quotations from the passage itself. By this point, I had also introduced the claim judge described in the previous post, which used another language model to examine whether the quotations supported the statements made about them. For the description of Argel Tal, it returned:

```json
{
    "i": 0,
    "verdict": "supports",
    "reason": "The quote directly describes the person named in the question."
}
```

The synthesis step produced the following answer, with a reference to Chapter Five of *Aurelian*:

> Lorgar recalled Argel Tal's face: gaunt, almost vampiric in its skeletal ferocity [1] [1].

I don't think there is anything wrong with the judge's assessment of that particular quotation. It does describe Argel Tal's appearance, and the model had correctly attributed the description to the novel. But if someone who hadn't read the Horus Heresy asked me who Argel Tal was, I wouldn't tell them about the shape of his face. I was hoping the model would recognise that it hadn't yet found much that would help answer the question and continue looking through the books, particularly since it already knew that there was a great deal of material about him in *The First Heretic*.

### The structured runs

I have two recordings of the structured approach using `gemma4:latest`. In one of them, the model obtained the character rollup and attempted to construct an answer using information from it, incorrectly attributing quotations to `c-2` before having read that passage. It subsequently requested `c-2` and found the same passage from *Aurelian* that the model read in the decoupled run. After several attempts at submitting an answer, it produced the following:

> Lorgar remembered Argel Tal's physical appearance, noting his face was gaunt and possessed the ferocity of something almost vampiric [1: "Argel Tal’s face: gaunt, almost vampiric in its skeletal ferocity"].

The other structured run didn't read any of the sample passages returned by the character lookup and instead constructed an answer from the rollup itself.

> N/A. Argel Tal is recognized as a Captain within the Seventh Assault Company [1: "Role: Captain, Seventh Assault Company"].

The source returned by the application was:

```json
{
    "n": 1,
    "chunk_id": "rollup-argel-tal",
    "kind": "book",
    "book_title": "(entity rollup)",
    "chapter": "Argel Tal",
    "author": "",
    "evidence": [
        "Role: Captain, Seventh Assault Company"
    ]
}
```

In the previous post, I mentioned my concern about the model mistaking the generated character entries for something it could cite from a novel. Here it had done exactly that. The role came from information extracted from a *Dramatis Personae*, but the text being cited was something my indexing process had constructed. The reference didn't tell me where to find the original description, and the application had even classified it as a book. The recorded judge verdict for this claim was `null`, so it had reached the answer without an affirmative verdict from the judge.

I had allowed the rollups to be indexed alongside the prose because I wanted them to appear in searches for character names. Following this problem, I removed them from ordinary passage searches and changed the validation process to reject them as citation targets. They remained available through `lookup_character`, where the model could use them to find passages from the novels.

### Trying another model

In the completed run using `gemma4:31b-cloud`, the model followed the character lookup with a passage search for `Argel Tal role background identity`. The first result came from Chapter Twenty-Four of *The First Heretic*, and among the remaining results were passages from *Betrayer*, [*The Underworld War*](https://www.goodreads.com/book/show/59615881-the-underworld-war) and *Angron*. Unlike the earlier runs, the model had now searched beyond the passages offered by the character lookup. However, it didn't request the full text of any of the results before submitting its answer.

> Argel Tal is a Captain within the Seventh Assault Company [1: "Role: Captain, Seventh Assault Company"] [1]. He is a Word Bearer [2] [2].

The first reference was again to the generated character entry. The second pointed to the following search result from *The First Heretic*:

```json
{
    "chunk_id": "c-14",
    "book_title": "The First Heretic",
    "chapter": "Twenty-Four",
    "kind": "narrative",
    "entities": [
        "Argel Tal",
        "Word Bearer",
        "Mark III Iron",
        "Lorgar",
        "Nostraman",
        "Malcharion",
        "Abaddon",
        "Horus Lupercal",
        "Eidolon",
        "Raldoron",
        "Sevatar"
    ],
    "snippet": "‘You think I feel fear?’ The scarred face twisted into something even sourer. ‘I have seen more than you know, Argel Tal. We have not been idle in the true Legion, while you danced at the galaxy’s edge, playing nursemaid to the Custodes.’ A"
}
```

The model had submitted `Word Bearer` as a quotation from this passage, explaining that the snippet identified Argel Tal as one. Those words appear in the entity list but not in the snippet returned by the search. They may occur elsewhere in the passage, but since the model never requested the full text, I couldn't establish from the recording that it had encountered them in the prose.

Even if I accepted the entity list as a source of information, the presence of Argel Tal and Word Bearer in the same list doesn't establish that Argel Tal belongs to the Legion. The information I had extracted only indicated that both expressions occurred somewhere in the passage. I hadn't extracted anything about the relationship between them. Both claims in the answer also had `null` judge verdicts, so neither had received an affirmative assessment from the judge.


```json
{
    "chunk_id": "c-18",
    "book_title": "Angron",
    "chapter": "Spine 3: Angron-7",
    "kind": "narrative",
    "entities": [
        "Argel Tal",
        "Grave-grub Khârn",
        "Word Bearer",
        "Lotara Sarrin",
        "Aurelian",
        "Kor Phaeron",
        "Calth"
    ],
    "snippet": "‘Focus,’ Argel Tal growled. ‘You are drifting, and your skill fades with your attention.’ Khârn disengaged with a twist of his axe blade, and attacked in a series of vicious, howling cuts."
}
```

It was a scene in which Argel Tal and Khârn were sparring, and I was glad to have come across it while asking about something else. It was the sort of scene I had wanted to revisit after reading *Betrayer*. The model hadn't gone on to read the passage, and none of the four runs made use of the references to related passages either. Much of the work I had done up to this point was concerned with making it easier for the model to find information in the novels. I hadn't given nearly as much thought to how it decided what information it needed in order to answer a question. When I asked who Argel Tal was, for instance, I would have expected it to look for information about his role in the Legion and some of the things that had happened to him in the books. Instead, it found a description of his appearance, established that the quotation supported that description and proceeded to answer the question. Checking the validity of the individual statements in an answer didn't tell me whether the model had found enough information to answer the question itself.

I also wanted to reconsider some of the ways I had been using the information extracted from the novels. If I wanted to revisit the friendship between Khârn and Argel Tal, I could now find passages in which both their names occurred. However, as the passage from *Aurelian* demonstrated, finding two names in the same passage doesn't necessarily mean that the two characters were together when the events in that passage took place. I would also have difficulty putting their encounters in chronological order. An author might describe something that happened several years earlier through a character's recollection, and the order in which the passages appear in a novel wouldn't necessarily tell me when those events took place.

Before making further changes to Cogitator, I'd like to look at some of the research and existing implementations concerned with retrieving information from narratives. I want to see how others have approached extracting information about events and relationships from novels, and whether that information can be used alongside ordinary text retrieval. I'd also like to explore whether knowing how the events in a story relate to one another would help the language model work out what else it needs to investigate before attempting an answer.
