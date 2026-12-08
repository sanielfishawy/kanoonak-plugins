---
name: legal-research
description: Research Egyptian legislation and Court of Cassation authority through Kanoonak, either independently or for a case. Use for direct or indirect requests to find, read, assess, and cite governing legal sources. Also use for requests to find books by a named author in Kanoonak or to limit research to that author’s books.
---

# Egyptian legal research

Use this skill for standalone legal research or to research the governing law at Stage 2 of the casework lifecycle.

Before the first Kanoonak tool call in a session, apply
[the package startup compatibility check](../casework/SKILL.md#startup-compatibility)
without activating the casework lifecycle, including its rule for a
subscription-required tool result. Do not duplicate or replace that check
here.

## Find or search books by author

Use `list_book_authors` when the user asks for an author’s books or wants research limited to them. Use the verified credits to answer the request. For author-limited research, use the returned book IDs to scope the search. Clarify the author when the ambiguity matters.

## Inspect the source page

When ambiguous wording could affect the analysis, page layout matters, or
the user asks to see the source, use `get_source_page` with the cited chunk
ID if the tool is available. Start with the whole page. If more detail is
needed, request a tight crop around the relevant line or paragraph. If the
image is unavailable or illegible, state what remains uncertain.

## Method

1. Identify the legal questions that the request or prepared case actually
   raises. Keep factual assumptions distinct from legal propositions.
2. Use `search_lexical` and `search_semantic` as complementary research aids.
   Use `get_article`, `get_ruling`, `expand`, `get_chunk`, and
   `list_documents` as useful to retrieve the governing legislation and Court
   of Cassation authorities. The tool contracts own query fields, filters,
   result expansion, and pagination.
3. Read every promising authority far enough to assess it in context; read any
   authority relied on for a holding or citation in full rather than relying on
   a search snippet.
4. Assess what each retrieved text actually establishes, its relevance to the
   question, and any material limit on applying it. Do not turn a party's
   position or a search result into law.
5. When research belongs to a prepared case, record the useful holdings,
   citations, and their application in the research file established by
   [the local-case-record rules](../casework/references/local-case-record.md).
   For an independent request, return the same source-grounded analysis in the
   form the user requested.

Retrieve and review the actual legal text before relying on it. Preserve
truthful uncertainty when the served sources do not answer the question. Add
no quota, research form, routing taxonomy, mandatory checker, or fixed report.
The judge remains responsible for any judicial decision.
