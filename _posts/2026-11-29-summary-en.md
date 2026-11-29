---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 24 items, 4 important content pieces were selected

---

**Technology News**
1. [Simon Willison argues code-generating LLMs beat image models for editable design](#item-tech-news-1) ⭐️ 7.0/10
2. [Google Reportedly Mandates MCP for AI Agent Access to Workspace](#item-tech-news-2) ⭐️ 7.0/10
3. [MiniMax model reproduces much of closed-source decompiler in internal test](#item-tech-news-3) ⭐️ 7.0/10

**Technology Blog**
1. [Pick the Smartest Affordable LLM, Not the Cheapest](#item-tech-blog-1) ⭐️ 4.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Simon Willison argues code-generating LLMs beat image models for editable design](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues that frontier text-output LLMs producing code-defined visuals—SVG, HTML/CSS, Canvas, Blender scripts, WebGPU shaders or PDFs—are more useful than dedicated image models for iterative design work because the output can be edited directly as code or in tools such as Inkscape and Adobe Illustrator. He demonstrates the approach with Gemini 4 Neon in AI Studio, prompting it to research and build an SVG kākāpō conservation poster and refining it over several turns; AI Studio does not render SVGs, so he supplied images to help the model spot visual errors. Willison says bitmap models such as Nano Banana and ChatGPT Images have improved at multi-turn editing but can show zoomed-in glitches, do not provide the guaranteed consistency of font-based typography, and offer no direct per-element or layer control—though he notes Ideogram 4.0&\#x27;s claimed JSON bounding-box control as a counterexample. He still recommends dedicated image models for photorealistic work, while favoring code-driven generation for diagrams, editable posters, UI components, visualizations and game assets.

rss · Simon Willison · Nov 28, 17:45

**「Background」** Dedicated image generators such as Stable Diffusion, DALL-E and Midjourney produce bitmap graphics, and newer LLM-driven image tools such as Nano Banana and ChatGPT Images still output flat pixels with text shapes rendered by the model rather than a typography system. By contrast, a text-output LLM can generate SVG, HTML/CSS or a script, leaving individual elements editable in tools such as Inkscape or Adobe Illustrator; that difference in editability is the basis for Willison&\#x27;s comparison.

**「Practical impact」** Designers and developers working on diagrams, posters, UI components, or game assets can ask a coding-agent-capable text LLM for SVG, HTML, or CSS output and then edit the text or individual elements directly in Inkscape, Illustrator, or Boxy SVG instead of re-prompting a bitmap model. The catch is that AI Studio does not render SVGs, so users must render the result themselves and feed screenshots back for visual corrections; for photorealistic images, the author still favors dedicated image models.

**Tags**: `#AI design`, `#code generation`, `#SVG`, `#LLM workflows`, `#image generation`

---

<a id="item-tech-news-2"></a>
### [Google Reportedly Mandates MCP for AI Agent Access to Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

Google is reportedly telling developers that, starting in February 2027, AI agents must access Gmail and the rest of the Workspace suite through Google&\#x27;s MCP servers rather than by calling REST APIs directly. The change would move the entry point for agents that read users&\#x27; email and documents to those MCP servers across Workspace. The Information&\#x27;s report prompted notable opposition among developers, and the available account provides no official Google confirmation or technical details such as migration requirements.

telegram · zaihuapd · Nov 29, 03:00

**「Background」** Google&\#x27;s developer documentation says MCP is required when AI agents or similar tools obtain data from Workspace APIs, and that from February 1, 2027, agents calling Workspace REST APIs directly are limited to Standard Tier quotas regardless of tier. Google had made eight Workspace MCP servers generally available on November 24 and published an API-terms clause requiring tools that are or are driven by an AI agent to reach Gmail, Drive, Calendar, and other Workspace apps through those servers.

**「Developer impact」** Developers whose agents read Gmail, Drive, or Calendar through direct REST calls must move those integrations onto Google&\#x27;s Workspace MCP servers by 1 February 2027; the published API terms require any tool that &quot;is or is driven by an AI Agent&quot; to use those servers. Existing direct-API agent flows therefore stop being a compliant access path, so teams should inventory agent-driven tools and validate MCP server configuration and authorization before the deadline.

<details><summary>References</summary>
<ul>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP Servers .</a></li>
<li><a href="https://developers.google.com/workspace/guides/quota-pricing">Understand Google Workspace API and MCP server pricing and...</a></li>
<li><a href="https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server">Configure the Gmail MCP server | Google for Developers</a></li>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP ... | Tech Stackups</a></li>

</ul>
</details>

**Tags**: `#Google Workspace`, `#MCP`, `#AI agents`, `#API policy`, `#developer ecosystem`

---

<a id="item-tech-news-3"></a>
### [MiniMax model reproduces much of closed-source decompiler in internal test](https://mp.weixin.qq.com/s/qUleB85D-VEQx4RO_Wfjsw) ⭐️ 7.0/10

MiniMax said a Nov. 28 internal evaluation had one of its models autonomously coordinate 2,000 sub-agent sessions in an isolated environment, generating about 2 million lines of Rust and reproducing much of a well-known closed-source binary decompiler. The company says a recompiled core shared library achieved binary-level interface compatibility with the original program; across 100 virtualization and obfuscation samples, single-attempt autonomous restoration succeeded 70% of the time, rising to 94% with eight samples and verifier feedback, and sample groups protected by VMProtect 3.x and Themida exceeded 90%. MiniMax cautioned that the test used an internal build and that the generated code only experimentally validated core modules, leaving a large gap to a commercial product that works without the original host. It said it is carefully considering limiting or removing end-to-end software-cloning capability in its official release.

telegram · zaihuapd · Nov 29, 05:11

**「Background」** Binary decompilers reconstruct higher-level, analyzable code from compiled executables, while commercial protectors such as VMProtect and Themida use virtualization and obfuscation to make that reconstruction harder. In this context, binary-interface compatibility is a stricter goal than source-level similarity: a replacement shared library must expose the same ABI so the original host program can load and call it.

**「Impact」** The claimed results on VMProtect 3.x- and Themida-protected samples suggest that vendors relying on those protections should reassess assumptions about binary obfuscation against agentic code reconstruction, while treating the figures as an unverified internal benchmark rather than a demonstrated product capability.

**Tags**: `#AI agents`, `#code generation`, `#reverse engineering`, `#software protection`, `#MiniMax`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Pick the Smartest Affordable LLM, Not the Cheapest](https://seangoedecke.com/just-pick-the-smarter-model/) ⭐️ 4.0/10

rss · Sean Goedecke · Nov 29, 00:00

**「Background」** A recurring response to each new LLM is that existing models are already smart enough, and choosing the smallest model that can do a task is sometimes treated as a core AI skill. Sean Goedecke rejects that view, arguing that in almost all cases one should pick the smartest model one can afford.

**「Solution」** His central economic point is that LLM users pay per token, not per solution. A model five times as expensive can be twice as cost-efficient if it reaches an answer in one-tenth the tokens, because it can see the answer instead of grinding. He also argues that real problems conceal stacks of other problems—under-provisioned databases, accidental code behavior, silently dropped signups—and a model only smart enough for the surface bug may not expose or fix the root causes. In his experience, sufficient intelligence makes identifying and solving those problems look easy, and he perceives qualitative differences between models minute by minute. He compares this to small teams of excellent engineers outperforming large groups of merely adequate ones. The case is made through analogy and personal experience rather than measured evaluation, with batch processing and mechanical rewrites as an exception.

**「Takeaway」** Goedecke&\#x27;s thesis is that intelligence is a qualitative advantage, not a quantity to ration, so individuals and companies should direct as much affordable intelligence—human or LLM—at a problem as they can.

**Tags**: `#LLM model selection`, `#AI cost tradeoffs`, `#AI-assisted development`, `#software engineering`, `#engineering judgment`

---