**English** · [Français](README.fr.md)

# Agentic methods

Reusable methods for building AI agent systems that produce readable deliverables.
No client data here: these are methods, not case studies.

## Methods

- **[GEO / AEO audit](geo-aeo-audit-method.md)**: measuring and improving a brand's
  visibility in AI answers (ChatGPT, Gemini, Perplexity, Google AI Overviews).
- **[Agentic reporting](agentic-reporting-method.md)**: structuring a monthly report
  that produces itself from documents that get dropped in.
- **[Multi-agent QC harness](multi-agent-qc-harness.md)**: adversarially verifying
  what agents produce, with a catch-and-correct controller after every write step.

## Six lessons from one night of agentic work

An agent-run document service, taken from prototype to a rehearsed deployment in a
single working night: a closed-list check on the sources a report cites, a mail-only
correction loop tested live, a server deployment rehearsed in a container before
buying the machine, the same task run on four different reasoning engines, and a
retrospective cost measurement of the whole engagement. Anonymised throughout: what
generalises is the method, never the case.

Lesson pages are written in French.

1. **[Source anchoring](lessons/01-source-anchoring.md)**: a generated report cited
   a source that was never submitted, and the output gate did not see it. The
   closed-list check that shuts that door.
2. **[Transparent correction loop](lessons/02-transparent-correction-loop.md)**:
   announcing a correction is not proving it. Block-level diff between passes,
   refusing to ship when the targeted area did not move, and answering honestly
   when the request was already satisfied.
3. **[Email as the only interface](lessons/03-email-as-only-interface.md)**: no
   portal, no app. State machine, SQLite as the ledger, pass ceiling, and the
   recipient guard that replies to the real sender rather than to a config file.
4. **[Rehearsing deployment in a container](lessons/04-rehearse-deployment-in-container.md)**:
   real systemd as PID 1, eight blocking gaps found before spending a euro on
   hosting, plus a lock that promised more than it held.
5. **[Engine agnosticism](lessons/05-engine-agnosticism.md)**: the same task on
   four engines from four families, one of them a local open-weights model. What it
   proves, what it does not, and why production calls the HTTP API rather than the
   agentic CLI (a factor of ~300 on cost).
6. **[Retrospective cost of an agent engagement](lessons/06-retrospective-cost.md)**:
   measuring machine and human time separately. Machine time exceeding human presence
   by an order of magnitude, half the bill going to context re-reads rather than to
   generated text, and file size telling you nothing at all about cost.

## Generic code

Four reusable, deterministic checks in [`code/`](code/): output gate, source
anchoring, block diff, numeric grounding. None of them calls a
model: same input, same verdict, every time.

## License

Prose: CC BY-SA 4.0 ([LICENSE](LICENSE)). Code: MIT ([LICENSE-CODE](LICENSE-CODE)).
By Ismaël Joffroy Chandoutis.
