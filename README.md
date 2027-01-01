# Purchasing agent in n8n

A crew texts what it needs. A person approves what gets ordered.

[Open the live demo](https://pushpendramishra35.github.io/n8n-purchasing-demo/)

An n8n workflow sample for an electrical contractor. It reads a material request in plain words, asks about anything unclear, drafts one order per vendor and waits for a named person to approve it.

## What you can try

- Send a clear request and approve the draft.
- Ask for "5 rolls of 12/2" and see it ask which cable you mean.
- Ask for 400 breakers and see the approval held until someone confirms the quantity.
- Close the page with a draft open and come back: your edits are still there.
- Look at the history: what came in, what was drafted, who decided and what they changed.
- Type your own request.

## Scope

A portfolio sample with a made-up catalogue, prices and vendors. No order is sent, and what you type stays in your browser, where the history and unfinished work are kept. The workflow was run in n8n 2.50.24 on 1 January 2027: a clear request, unclear ones, a held quantity, a rejection a second approval of the same order, which was refused, and six requests at the same moment, which each got their own line in the history. The page runs the same rules as its code steps, without a language model and without a live n8n behind it. Not affiliated with n8n.

This repository holds the built page. The source is private.
