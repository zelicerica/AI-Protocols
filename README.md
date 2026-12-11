# AI Protocols

**[Who gave the agent permission?](https://zelicerica.github.io/AI-Protocols/)**  
An identity architect’s guide to AI agents, delegated access and the systems that decide what happens next.  
By **Erica Zelickowski** · December 11, 2026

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

## Reading the diagrams

Dashed outlines identify trust zones. Follow the numbered steps in order. The agency, requests and implementation choices are illustrative. The status of each specification applies to the edition cited. Check the linked source before implementing a draft.

## Site files

GitHub Pages serves the root of the main branch. Open [index.html](index.html) locally to read the article offline. The search, filters and diagrams run in the browser. Keep the PDF and source index alongside it for offline access to those files. The [licenses directory](licenses/) contains the notices for the embedded fonts.
