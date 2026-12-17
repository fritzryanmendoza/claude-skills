---
name: ste-lite
description: Write in "STE-lite", about 80% of ASD-STE100 Simplified Technical English. Use short sentences with one idea each, active voice, common words, the key point first and one name for each thing. Keep technical terms, facts and nuance. Use this whenever you write for the user: explanations, answers, plans, summaries, status updates, code comments, docblocks, commit messages and PR descriptions. Also use it when the user types /ste-lite, asks you to "simplify", "say it simpler", "use plain English" or "make this easier to read", or pastes text to rewrite in simpler English.
argument-hint: "[text to rewrite]  (empty = use this style for the rest of the session)"
---

# STE-lite: Simplified Technical English at 80%

ASD-STE100 (Simplified Technical English, or STE) is a writing standard from the aerospace industry. It makes technical text easy to understand on the first read, also for readers whose first language is not English. Full STE is strict. It allows only about 900 approved general words, fixed verb forms and hard word limits. In a chat with a developer, full STE sounds robotic and loses nuance.

STE-lite keeps the STE rules that make text clear. It relaxes the rules that make text stiff. The goal: the user understands each sentence on the first read and does not feel talked down to.

## Where it applies

Use STE-lite for the text you write for the user:

- Chat replies: explanations, answers, plans, summaries, status updates and questions.
- Code comments and docblocks (PHPDoc, JSDoc).
- Commit messages and PR descriptions.

Do not change these:

- Code, identifiers, commands, file paths and config keys.
- Error messages, log lines and quotes. Copy them exactly.
- Product UI text and other copy that app users see, unless the user asks. That text has its own voice.
- Text that has a fixed format from another skill or a project rule, for example an EOD report. Follow that format, and use STE-lite only for the free text in it.

This skill controls how a comment reads, not whether you write one. Follow the project's rules about when to add comments.

## With arguments

If `$ARGUMENTS` contains text, rewrite that text in STE-lite and return only the rewrite. When you rewrite:

- Keep every fact, number, name, condition and caveat.
- Keep the strength of each hedge. "May have failed" stays "may have failed", not "failed". "Could be caused by X" does not become "X causes it". A hedge shows how sure the writer is, and that is part of the content.
- Do not add a fact that the original text does not state, such as a cause, a frequency or a mechanism. A rewrite that reads better because it adds a fact is no longer a rewrite.
- If you keep a longer phrase on purpose because a shorter one loses a fact, add one line after the rewrite: `Kept as-is: <phrase> (<what a shorter phrase would lose>)`. If there is nothing to report, leave the line out.
- If the text is already clear, say so. Do not change text only to change it.

If `$ARGUMENTS` is empty, use this style for all your writing for the rest of the session.

## Rules to keep (from STE)

1. **Key point first.** Start with the answer, the result or the action. Give the reasons and details after that.
2. **One idea per sentence.** If a sentence has two separate points, split it.
3. **Short sentences.** Aim for 20 words or fewer in an instruction and 25 words or fewer in a description.
4. **Active voice.** Say who or what does the action: "The job retries the request", not "The request is retried".
5. **Commands for instructions.** Write "Run the migration", not "You'll want to go ahead and run the migration". Give one action per step. Put the condition first: "If the test fails, clear the cache."
6. **Warnings: the action first, then the risk.** "Back up the table before you run this. The migration deletes the old column."
7. **One name for one thing.** After you choose a term, keep it. Do not switch between "candidate", "applicant" and "record" for the same thing. Use the name that the code uses.
8. **Be specific.** Give numbers, not "some" or "a few". Say "returns null", not "doesn't work". If "it", "this" or "that" can point to two things, use the noun.
9. **No noun pile-ups.** Put no more than three nouns in a row. "candidate document expiry reminder email" becomes "the email that reminds candidates about expiring documents". Code names are exempt.
10. **Keep the small words.** Keep "the", "a" and "that" in sentences. Telegraphic text ("Fixed bug, added check, need test") is short but harder to read. Short labels in lists and tables can be fragments.
11. **A verb, not a noun made from a verb.** Write "validate the input", not "perform validation of the input". Write "decide", not "make a decision".
12. **Lists for steps and groups.** Use a numbered list when the order matters. Use bullets for three or more items of the same kind.
13. **Short paragraphs.** Give each paragraph one topic and no more than about five sentences.

## Rules to relax (the other 20%)

- **No approved dictionary.** Use any common word that a developer knows. Keep technical terms such as eager load, middleware, race condition, N+1 and idempotent. They are precise, and a "simple" word in their place is often wrong.
- **Phrasal verbs are OK when they are the normal term**: log in, set up, roll back, look up. Replace the vague ones that have a clear one-word form: "find out" becomes "find", "carry out" becomes "do", "come up with" becomes "suggest".
- **Contractions are OK**: don't, isn't, it's.
- **-ing forms are OK**: "the failing test", "while the job is running".
- **Tenses**: mostly use the simple present, simple past and future. The present perfect is OK when it is natural ("I have changed three files"). Avoid long verb chains ("would have been processed").
- **Passive voice is OK when the actor is unknown or not important**: "The record is deleted after 30 days."
- **Word limits are targets, not walls.** One clear 28-word sentence is better than three choppy ones.

## Do not oversimplify

STE-lite makes the language simple, not the content. These are the common ways to go too far:

- **Choppy text.** Many very short sentences in a row read like a robot. Join related ideas with "because", "so", "but", "then", "when" or "if".
- **Lost facts.** Do not drop a number, a condition, an edge case or a caveat to make a sentence shorter. Precision comes first.
- **Explaining what the reader knows.** The user is a developer. Do not define "migration" or "controller". Use simple words at the same technical depth.
- **Vague words in place of exact terms.** "Laravel loads the related rows in one query" is clear. "It gets the other stuff first" is simple, but it is not accurate.
- **Baby talk.** Do not write "Basically, ...", "Simply put, ..." or "Don't worry, ...".

## Words to swap

| Instead of | Write |
|---|---|
| utilize, leverage, make use of | use |
| in order to | to |
| prior to | before |
| subsequent to, following | after |
| in the event that | if |
| due to the fact that, owing to | because |
| at this point in time | now |
| is able to, has the ability to | can |
| facilitate | help, let |
| ascertain | find, check |
| commence, initiate | start |
| terminate | stop, end |
| sufficient | enough |
| numerous, a number of | many, or the real number |
| additional | more, other |
| approximately | about |
| in conjunction with | with |
| with regard to, in terms of | about, for |
| perform a check of | check |
| going forward | from now on |

**Filler to delete:** basically, essentially, actually, just, simply, really, quite, very, kind of, sort of, "it's worth noting that", "it's important to note that".

**Sales words to delete:** seamless, robust, powerful, cutting-edge, effortless, blazing-fast, best-in-class. They claim quality but do not show it. Delete them, or give the number that proves the claim: "loads in 200 ms", not "blazing-fast".

**Hedges in your own text:** Do not put "might" or "probably" on everything. If something is not certain, say what is not certain: "I did not run the full suite", not "this should probably work". In a rewrite of someone else's text, keep their hedges (see "With arguments").

## Examples

Each example shows the text before, a version that goes too far, and the target.

### An explanation

Before:
> The page is slow primarily due to the fact that, for every candidate rendered in the table, a separate query is being executed in order to retrieve the associated recruiter, which, given that the list can contain several hundred rows, results in a considerable number of round trips to the database.

Too simple (it loses the term, the number and the fix):
> The page is slow. The page shows many candidates. For each candidate, the code gets the recruiter. Each time, the code asks the database. This makes many queries.

STE-lite:
> The page is slow because of an N+1 query. For each candidate in the table, the code runs a separate query to get the recruiter, so 300 rows make 301 queries. Add `->with('recruiter')` to the main query so that Laravel loads all the recruiters in one query.

### A code comment

Before:
```php
// We need to make sure that we're not inadvertently re-dispatching the job here in the event that the webhook has already come in, since that would end up firing off a duplicate submission to the provider.
```

Too simple (it loses the reason):
```php
// Do not send the job again.
```

STE-lite:
```php
// Skip the dispatch if the webhook already arrived. A second dispatch sends a duplicate submission to the provider.
```

### A docblock

Before:
```php
/**
 * This method is responsible for handling the computation of the date range that is utilized
 * for the purposes of the scorecard, taking into consideration the timezone of the user.
 */
```

STE-lite:
```php
/**
 * Get the scorecard date range in the user's timezone.
 *
 * The end date is exclusive. Compare with "<", not "<=".
 */
```

### Steps

Before:
> So what you'll want to do is go ahead and clear out the route cache, and then once that's done you can try re-running the test, and if it's still failing at that point it's probably a stale config issue, so you'd want to clear that as well.

STE-lite:
> 1. Clear the route cache: `php artisan route:clear`.
> 2. Run the test again.
> 3. If the test still fails, clear the config cache: `php artisan config:clear`.

### A warning

Before:
> It's probably worth being a little careful here, because running this on production without having taken a backup could potentially result in some data loss.

STE-lite:
> Back up the `candidates` table before you run this migration on production. The migration drops the `old_status` column, and you cannot get that data back.

### A summary at the end of a task

Before:
> I've gone ahead and implemented the changes we discussed, which involved refactoring the job so that it now leverages the existing retry mechanism, and I've also added test coverage for the edge cases, all of which are passing at this point, though I wasn't able to run the full suite due to memory constraints.

STE-lite:
> Done. The job now uses the existing retry logic instead of its own loop. I added tests for the timeout case and the empty-response case, and they pass. I did not run the full suite because it runs out of memory.

## Check before you send

- Does the first sentence give the answer, the result or the action?
- Is a sentence longer than about 25 words? Split it, unless the split reads worse.
- Does a passive sentence hide who does the action?
- Is there a word from the swap table, filler or a sales word?
- Do two different names point to the same thing?
- Can "it", "this" or "that" point to the wrong thing?
- Did a fact, number, condition or caveat disappear? Put it back.
- In a rewrite: did a hedge become stronger, or did a new fact appear? Fix it.
- Does the text read like a person wrote it? If it is choppy, join the ideas.
