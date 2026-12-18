# Learning capture system

A side-by-side setup for learning from courses in a language I don't read yet (starting with Digital Norway's Norwegian course "Kom i gang med Microsoft 365 Copilot i virksomheten – en guide for ledere", 44 min, 4 modules).

Built: 17 Dec 2026. Cost: free (BI Microsoft 365 account + browser).

## How it works

```
+----------------------------+----------------------------+
|  LEFT: course in browser   |  RIGHT: Copilot Chat (BI)  |
|  (Norwegian)               |  translate + summarise     |
+----------------------------+----------------------------+
        |  copy text or screenshot (Win+Shift+S)
        v
  Copilot output  ->  pasted into the module note  ->  I add my own thinking
```

1. **Split the screen.** Course on the left, Copilot Chat (m365.cloud.microsoft/chat, signed in with BI) on the right, in two browser windows (Win + Left / Win + Right). Any browser works; Brave may need Shields off for Microsoft sign-in.
2. **Capture.** At the end of each section, use the PageMarkdown browser extension to copy the page as Markdown (see "My improvement" below). Use a screenshot (Win+Shift+S) only for images or slides that have no text.
3. **Translate and summarise.** Paste it into Copilot Chat with the saved prompt below.
4. **Write it down.** Paste Copilot's output into the module note, then fill in the "My thinking" part myself.
5. **Check.** Spot-check one translation per module against the original. Note any mistakes Copilot made.

Video with Norwegian audio: turn on the browser's live captions and translate them, or pause and screenshot the slide.

## My improvement: copy the page as Markdown, not as screenshots

The usual approach is to screenshot each page and paste the screenshot into Copilot. I found that too slow, and screenshots miss text that is hidden or folded away on the page.

LLMs work best with clean text, so I installed the **PageMarkdown** extension (from the Chrome Web Store, which also works in Brave). For each lesson I copy the page as Markdown with the extension and paste it straight into Copilot Chat.

| | Screenshots | Page as Markdown |
|---|---|---|
| Speed | One capture per screen, then upload | One click per page |
| Completeness | Only what is visible | The whole page, including expandable and embedded text |
| Accuracy | Depends on reading text from an image | Exact source text |

Lesson: before automating a task, check what format the AI actually needs. Here it needed text, not pictures.

## Saved prompt for Copilot Chat

> You are my study assistant. I'm taking a Norwegian course about Microsoft 365 Copilot for business leaders. For the text or screenshot I paste:
> 1. Translate it into plain English.
> 2. Give the 3 key points as bullets.
> 3. List any Norwegian business terms with their English meaning.
> Only use what is in the source. If something is unclear, say so.

## Module note template

```markdown
# Module N: <English title>
Date: | Time spent:

## What the course says (from Copilot, checked)
- 
- 
- 

## Norwegian terms
| Norsk | English |
|---|---|

## My thinking
- Key insight in my own words:
- How this applies to a small business:
- Question to bring to the Monday check-in:

## Copilot check
- Translation accurate? yes / partly / no. What was off:
```

## Why it is built this way
- It uses only tools I already have, with no paid licence or trial.
- Each use of Copilot is also practice in using AI for knowledge work. The "Copilot check" line records how accurate it was.
- The notes are in Markdown, so they can go straight into my public GitHub portfolio.
- My own thinking is kept separate from the AI output, so the portfolio shows my judgement, not just translations.

## Rules
- Only public course content and my own reflections. Nothing confidential from any organisation I work with.
