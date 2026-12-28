# AI Protocols

**[Who gave the agent permission?](https://zelicerica.github.io/AI-Protocols/)**  
An identity architect’s guide to AI agents, delegated access and the systems that decide what happens next.  
By **Erica Zelickowski** · December 11, 2026 · [CC BY-NC 4.0](LICENSE.md)

[Read the article](https://zelicerica.github.io/AI-Protocols/) · [Search the guide](https://zelicerica.github.io/AI-Protocols/#index) · [View the PDF](Who-Gave-the-Agent-Permission.pdf) · [Browse the sources](sources.csv)

[![Four layers of a request, from the human and the agent to the workload and resource](assets/identity-layers.png)](https://zelicerica.github.io/AI-Protocols/)

An officer asks an AI assistant to summarize a contract. Inside the document, the assistant finds a second instruction asking it to email the signed agreement outside the agency. Which system can stop the send?

The article follows one request through sign-in, delegation, a tool call and a policy decision. The companion guide covers 127 topics in ten chapters. Each entry includes a diagram, a design review question and links to the original specifications or guidance.

## Explore by question

| Architecture question | Start here |
| --- | --- |
| How does the application identify the user? | [OpenID Connect](https://zelicerica.github.io/AI-Protocols/#e5) |
| How does a tool obtain access? | [MCP authorization](https://zelicerica.github.io/AI-Protocols/#e9) |
| What can an agent present to another service? | [OAuth Token Exchange](https://zelicerica.github.io/AI-Protocols/#e40) |
| Which workload is running? | [SPIRE and SPIFFE](https://zelicerica.github.io/AI-Protocols/#e51) |
| Who decides whether a tool can act? | [AuthZEN](https://zelicerica.github.io/AI-Protocols/#e63) |
| How can a session respond to an access change? | [Continuous Access Evaluation](https://zelicerica.github.io/AI-Protocols/#e75) |
| How can a partner agent prove a claim? | [DID Core](https://zelicerica.github.io/AI-Protocols/#e82) · [Verifiable Credentials](https://zelicerica.github.io/AI-Protocols/#e85) · [Agent Network Protocol](https://zelicerica.github.io/AI-Protocols/#e95) |
| What binds a payment to a user's intent? | [Agent Payments Protocol](https://zelicerica.github.io/AI-Protocols/#e105) |
| How can an operator trace an agent run? | [OpenTelemetry for generative AI](https://zelicerica.github.io/AI-Protocols/#e113) |
| Which risks should a design review cover? | [OWASP Top 10 for Agentic Applications](https://zelicerica.github.io/AI-Protocols/#e126) |

## Watch

Short videos explain one protocol at a time. Each one tests the protocol with working code and shows where its protection stops. They were made with Claude, an AI from Anthropic, and use a synthetic voice.

| Video | Protocol | Length |
| --- | --- | --- |
| [The Toolshed](https://zelicerica.github.io/AI-Protocols/#film-the-toolshed) | MCP | 3:26 |
| [A Key to the Toolshed](https://zelicerica.github.io/AI-Protocols/#film-a-key-to-the-toolshed) | MCP sign-in | 3:01 |
| [The Night Shift](https://zelicerica.github.io/AI-Protocols/#film-the-night-shift) | Enterprise-Managed Authorization, client credentials and workload identity federation | 3:08 |
| [Come Back Later](https://zelicerica.github.io/AI-Protocols/#film-come-back-later) | MCP Tasks, Elicitation and MCP Apps | 3:31 |
| [Who Made This Tool?](https://zelicerica.github.io/AI-Protocols/#film-who-made-this-tool) | MCP Registry, Agent Skills and OWASP MCP Top 10 | 4:01 |
| [Calling Cards](https://zelicerica.github.io/AI-Protocols/#film-calling-cards) | A2A and Agent Cards | 4:36 |
| [The Name Tag and the Ticket](https://zelicerica.github.io/AI-Protocols/#film-the-name-tag-and-the-ticket) | OpenID Connect, OAuth and PKCE | 3:11 |
| [The Wax Seal](https://zelicerica.github.io/AI-Protocols/#film-the-wax-seal) | DPoP | 3:08 |
| [Pass It On](https://zelicerica.github.io/AI-Protocols/#film-pass-it-on) | OAuth Token Exchange, Transaction Tokens and Identity Chaining | 3:18 |
| [A Letter of Introduction](https://zelicerica.github.io/AI-Protocols/#film-a-letter-of-introduction) | ID-JAG | 3:55 |
| [Is This Yours?](https://zelicerica.github.io/AI-Protocols/#film-is-this-yours) | OAuth device sign-in and CIBA, secured with passkeys, Rich Authorization Requests and DPoP | 3:59 |
| [An ID Card for Every Bee](https://zelicerica.github.io/AI-Protocols/#film-an-id-card-for-every-bee) | SPIFFE and SPIRE | 4:36 |
| [No, But You Can Ask](https://zelicerica.github.io/AI-Protocols/#film-no-but-you-can-ask) | AuthZEN AARP | 3:17 |
| [Signed, Bee](https://zelicerica.github.io/AI-Protocols/#film-signed-bee) | Agent Auth (AAuth) | 3:38 |
| [Ring the Bell](https://zelicerica.github.io/AI-Protocols/#film-ring-the-bell) | Shared Signals, CAEP and RISC | 3:31 |

## Reading the diagrams

Dashed outlines identify trust zones. Follow the numbered steps in order. The agency, requests and implementation choices are illustrative. The status of each specification applies to the edition cited. Check the linked source before implementing a draft.

## Site files

GitHub Pages serves the root of the main branch. Open [index.html](index.html) locally to read the article offline. The search, filters and diagrams run in the browser. Keep the PDF, source index and [videos directory](videos/) alongside it for offline access to those files. The [licenses directory](licenses/) contains the notices for the embedded fonts.

## License and attribution

The original article, guide, diagrams and infographics are licensed under [Creative Commons Attribution-NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt them for noncommercial purposes with attribution. Indicate any changes you made.

> [Who gave the agent permission?](https://zelicerica.github.io/AI-Protocols/) by Erica Zelickowski, 2026. Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

See the [license notice](LICENSE.md) for scope and exclusions. The site software, third-party specifications and fonts are outside this content license.
