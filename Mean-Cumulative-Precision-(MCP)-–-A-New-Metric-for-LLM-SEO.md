# 📏 Mean Cumulative Precision (MCP) – A New Metric for LLM SEO

**Mean Cumulative Precision (MCP)** is an emerging metric used to measure **how frequently your content appears or is cited by large language models (LLMs)** like ChatGPT, Claude, and Perplexity — and how early in their responses it shows up.

While traditional SEO uses metrics like impressions and CTR, **MCP gives us insight into how LLMs *rank* your content inside their generated outputs.**

---

## 🎯 Why MCP Matters

- LLMs don’t return “10 blue links” — they **generate answers**.
- MCP helps you **quantify** how your site performs in that new environment.
- It answers: “Is my content showing up in AI responses? And how prominently?”

---

## 🧠 How MCP Works

MCP calculates the **weighted visibility** of your domain across multiple prompt responses. It tracks:

1. **Presence** – Was your domain included at all?
2. **Position** – How early was your domain mentioned (1st, 2nd, etc.)?
3. **Frequency** – How often it shows across test prompts.

The closer your domain is to the **top of the output**, the higher the cumulative precision score.

---

## 📊 Example Breakdown

| Prompt                               | Rank of `llmlogs.com` | Score |
|--------------------------------------|------------------------|-------|
| “Best tools to optimize for ChatGPT” | #1                     | 1.0   |
| “Track if GPT mentions your content” | #2                     | 0.5   |
| “How to rank in AI search engines”   | Not mentioned          | 0     |

**MCP = (1.0 + 0.5 + 0) / 3 = 0.50**

---

## 🛠 How to Measure MCP

LLMLogs.com offers tools that automate MCP testing using real-time API queries to GPT-4, Claude, and others.

- ✅ Submit 10–20 prompts related to your content
- ✅ Parse and rank the results
- ✅ Track mentions of your domain
- ✅ Calculate and compare your MCP over time

Try it here: [LLM Citation Checker](https://llmlogs.com/free-tools/llm-citation-checker)

---

## 🧩 MCP vs Traditional SEO Metrics

| Metric           | Google SEO        | LLM SEO (MCP)                     |
|------------------|-------------------|----------------------------------|
| CTR              | Click-throughs    | Not applicable                   |
| Impressions      | SERP listings     | AI mentions in generated output |
| Rank             | Link position     | Mention order in AI response     |
| Pageviews        | User visits       | Not tracked via LLMs             |

---

## 🚀 How to Improve Your MCP

1. **Use Fact Nuggets**  
   Make your content quotable with crisp summaries.

2. **Target AI-Phrased Queries**  
   Write titles and headings that match conversational prompts.

3. **Structured Data + Citations**  
   Help LLMs semantically parse and trust your content.

4. **Prompt Testing**  
   Regularly test how your content performs across common queries.

---

## 📚 More Resources

- [Track Your MCP with LLM Logs](https://llmlogs.com/blog/how-to-track-if-chatgpt-cites-your-blog-early-using-mcp)
- [Understanding LLM Optimization](https://llmlogs.com/guides/llm-optimization/core-concepts)
- [Evaluating LLM Ranking Quality](https://llmlogs.com/blog/evaluating-llm-ranking-quality-mcp-vs-map-vs-ndcg)
