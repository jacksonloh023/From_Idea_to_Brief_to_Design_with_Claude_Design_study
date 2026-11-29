# From Idea to Brief to Design with Claude Design

This independent write-up is intended for personal study and non-commercial use only.

Based on Anshika Agarwal’s DataCamp code-along, recorded November 17, 2026. The lesson page embeds a video, so I used the English auto-generated transcript of DataCamp’s published recording for the walkthrough. Sources accessed November 29, 2026. [DataCamp lesson](https://app.datacamp.com/learn/code-alongs/from-idea-to-brief-to-design-with-claude-design) · [DataCamp recording](https://www.youtube.com/watch?v=mm3gykmKbFA) · [Session resources](https://media.datacamp.com/cms/resources---from-idea-to-brief-to-design-with-claude-design.pdf)

## 1. The problem and when this approach helps

“Build a laptop-loan page” leaves important decisions open. Who needs a laptop? What counts as a successful request? What can a visitor do when every device is taken? A generative AI tool can fill in those gaps and produce a convincing screen in one pass. It can also fill them in with policies, data, and behaviors nobody agreed to. A **design brief** records the user, the problem, the goal, the required behavior, and the limits so you have something concrete to review.

Use the workflow when you have a defined audience and want to compare layouts, refine wording, or try a flow before investing in development. Start with discovery when you lack evidence about the problem. Use real scenarios and human testing when a decision affects money, access, privacy, or trust. For an unfamiliar model output, ask which input supports each important claim and mark any unsupported explanation as an **assumption**, an idea that still needs checking.

In the session, Agarwal uses **Trimly**, a mobile subscription manager, to explore how Maya, an illustrative user, could see recurring costs and act before a trial renews. She compares four ways to organize the experience and keeps the spending overview as the main screen while drawing useful actions from the other options. She presents an interactive prototype with spending totals, subscription review, cancellation confirmation, and reminders. Some outputs were prepared earlier, and the session points learners to later usability testing and implementation. [Trimly setup](https://www.youtube.com/watch?v=mm3gykmKbFA&t=877s) · [Choosing a direction](https://www.youtube.com/watch?v=mm3gykmKbFA&t=3156s) · [Prototype walkthrough](https://www.youtube.com/watch?v=mm3gykmKbFA&t=3806s)

## 2. The workflow from idea to handoff

A **prompt** is an instruction or question you give the model. Agarwal’s prompt structure combines the situation, a specific request and expected output, rules the response must follow, and examples when they help. Start with your own account of what you know, then ask the tool to help you find gaps. For Claude Design, Anthropic documents an editable design **artifact**, a saved piece of work that appears beside the conversation, with direct canvas edits and feedback through chat. Start from Design in the Artifacts tab or in a conversation. Anthropic schedules the standalone Claude Design site to close on December 14, 2026. [Prompt structure](https://www.youtube.com/watch?v=mm3gykmKbFA&t=921s) · [Anthropic’s Claude Design guide](https://support.claude.com/en/articles/14604416-get-started-with-claude-design) · [Anthropic’s migration notice](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)

```mermaid
flowchart TD
    A["Idea and known facts"] --> B["Frame the problem and plan research"]
    B --> C["Write and approve the design brief"]
    C --> D["Compare rough layouts and choose a direction"]
    D --> E["Build an interactive prototype"]
    E --> F{"Does it meet the brief and pass review?"}
    F -->|Refine an interaction| E
    F -->|Check an assumption| B
    F -->|Ready for handoff| G["Hand off design and verify implementation"]
```

| Step | Input | Output and human check |
| --- | --- | --- |
| 1. Set up context | A product manager’s request, known evidence, and a **persona**, a short description of a representative user | A shared project with source notes and instructions to flag assumptions and avoid invented metrics or quotes. Write down what you already know before prompting. [Project setup](https://www.youtube.com/watch?v=mm3gykmKbFA&t=1903s) |
| 2. Understand the problem | The context, known pain points, and open questions | A short research plan with neutral interview questions and a list of claims to verify. Check the cited sources and interview real people. Record observations and interpretations separately. [Research and judgment](https://www.youtube.com/watch?v=mm3gykmKbFA&t=2040s) |
| 3. Define the brief | Research notes, the initial request, and unresolved assumptions | A design brief with the audience, problem, goal, required **states** (conditions the interface can show), constraints, scope, and open questions. Give each important requirement an **acceptance criterion**, a result a reviewer can observe. [Design brief](https://www.youtube.com/watch?v=mm3gykmKbFA&t=2755s) |
| 4. Explore and decide | The approved brief and two or more plausible ways to meet it | **Wireframes**, rough layouts that show what goes where. Ask the tool to critique each one against the brief and challenge your preferred direction. Record the chosen direction and the reason for choosing it. [Wireframes and critique](https://www.youtube.com/watch?v=mm3gykmKbFA&t=2975s) |
| 5. Build the prototype | The chosen wireframe, required states, approved copy, and a **design system**, shared components and rules for typography, color, and spacing | A **prototype**, a model of the experience you can click through. Ask for a short list of implementation assumptions and tasks to try with users. [Design system and prototype](https://www.youtube.com/watch?v=mm3gykmKbFA&t=3348s) |
| 6. Review, refine, and hand off | The prototype, brief, wireframe, and sample scenarios | A revised design with a state-by-state review record, any gaps, and expected behavior for engineers. Click through success and recovery. Check keyboard focus, labels, contrast, and narrow screens. Independently check totals and status wording wherever they carry meaning. [Prepublication review](https://www.youtube.com/watch?v=mm3gykmKbFA&t=3728s) · [W3C accessibility checks](https://www.w3.org/WAI/test-evaluate/preliminary/) |

For a handoff, give engineering the approved layouts, copy, interaction rules, and an example for each state. For release, test the implemented behavior with realistic data, including loading, failures, and narrow screens, and observe representative users completing the main task. This guide uses **ready for handoff** for a design that meets its brief and **ready for release** for software that passes those implementation checks.

### A prompt you can reuse

```text
Context
Library members need to request a laptop and understand what to do
when all devices are on loan. The borrowing desk owns the waitlist.

Request
Sketch two mobile layouts. For each, show the entry point, the request
received screen, and the unavailable screen. Compare the layouts against
the brief and describe one trade-off for each.

Rules
Use plain language and synthetic data. Flag assumptions.
Treat a received request as pending until staff confirm it.
The unavailable screen must direct members to the borrowing desk.

Example
A member should be able to answer “What do I do next?” from either outcome.
```

### How to do this in Codex

Claude Design gives you a canvas to iterate on and provides a documented handoff to Claude Code. With Codex, you can follow the same brief → prototype → review workflow inside a folder or repository. The output is runnable interface code and changes you can inspect, such as component files and tests. An approved screenshot or Claude Design export can serve as a reference. Include the written interaction rules too, since a screenshot captures one moment in the flow. [Anthropic’s Claude Design guide](https://support.claude.com/en/articles/14604416-get-started-with-claude-design) · [OpenAI’s screenshot-to-prototype example](https://learn.chatgpt.com/docs/prompting#prototype-from-a-screenshot)

1. Put the feature brief in `brief.md`. Add approved references and your existing component names or paths. Use `AGENTS.md` for standing repository instructions such as the design system location and test commands. [OpenAI’s `AGENTS.md` guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
2. Ask Codex to restate the user flow and identify missing decisions before editing. Review a rough layout, then ask it to implement the chosen direction with local data and the existing components.
3. Run a local preview. In the Codex desktop app you can use the built-in browser when available. Check a phone-width viewport, keyboard-only operation, and each required state. Have Codex report the cases it ran and any remaining decisions. [OpenAI’s browser guide](https://learn.chatgpt.com/docs/browser)

```text
Read brief.md and the repository instructions. Summarize the user flow
and flag decisions the brief leaves open. Then implement the approved
layout using existing components and synthetic availability data.
Show both outcomes: request received and no laptops available.
Verify both outcomes at phone and desktop widths and check keyboard
navigation. Report the files changed, checks run, and assumptions.
```

## 3. Worked example for library laptop loans

Library members need a way to ask for a laptop loan and know what to do when stock runs out. This exercise previews two possible outcomes on one page. It uses fictional copy and stores no member information.

### Set up the practice folder

Use Windows PowerShell with **Python 3.12.11**. The script uses Python’s standard library, which ships with Python. It needs no third-party packages or credentials.

```powershell
$python = 'python'
& $python --version
```

If that command shows a different version or Python is missing, you can use **uv 0.13.7**, a Python version manager, to download the pinned interpreter once. This optional setup needs internet access. [Astral’s setup guide](https://docs.astral.sh/uv/guides/install-python/)

```powershell
uv --version
uv python install 3.12.11
$python = uv python find --offline --managed-python 3.12.11
```

Keep using the same PowerShell window. The following commands create a fresh practice folder and save the sample brief as `brief.json`. **JSON** is a text format for structured data. Here, `requested` means the library received the request and `unavailable` means there are no laptops to lend.

```powershell
if ((& $python --version) -ne 'Python 3.12.11') { throw 'Use Python 3.12.11 for this exercise.' }
$practice = Join-Path ([System.IO.Path]::GetTempPath()) ('library-loan-study-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $practice | Out-Null
Set-Location -LiteralPath $practice
@'
{
  "product": "Library laptop loan",
  "audience": "Library members who need a laptop for home use",
  "goal": "Preview the possible outcomes of a laptop loan request.",
  "required_states": ["requested", "unavailable"],
  "unavailable_recovery": "Visit the borrowing desk to ask about the waitlist."
}
'@ | Set-Content -Encoding utf8 brief.json
```

Copy the next block into the same PowerShell window to create `prototype.py`.

```powershell
@'
import argparse
import json
import sys
from html import escape
from pathlib import Path


def mock_model_call(brief, fixture):
    draft = {
        "requested": ("Request received", "The library will contact you if a laptop is assigned.")
    }
    if fixture == "complete":
        draft["unavailable"] = ("No laptops available", brief["unavailable_recovery"])
    return draft


def render_prototype(brief, draft):
    scenarios = "\n".join(
        f"<details><summary>{escape(title)}</summary><p>{escape(copy)}</p></details>"
        for title, copy in draft.values()
    )
    return f"""<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{escape(brief['product'])}</title>
  <style>
    body {{ max-width: 36rem; margin: 2rem auto; padding: 0 1rem; font: 1rem/1.5 system-ui; }}
    details {{ border: 1px solid #777; padding: .75rem; margin-block: .75rem; }}
  </style>
</head>
<body>
<main>
  <h1>{escape(brief['product'])}</h1>
  <p>{escape(brief['goal'])}</p>
  <p>Open each practice scenario to review its message.</p>
  {scenarios}
</main>
</body>
</html>
"""


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--fixture", choices=("complete", "success-only"), default="complete")
    parser.add_argument("--output", type=Path, default=Path("prototype.html"))
    args = parser.parse_args()

    brief = json.loads(Path("brief.json").read_text(encoding="utf-8-sig"))
    draft = mock_model_call(brief, args.fixture)
    missing = [state for state in brief["required_states"] if state not in draft]
    if missing:
        print(f"REVIEW FAIL: missing required state(s): {', '.join(missing)}", file=sys.stderr)
        return 1

    args.output.write_text(render_prototype(brief, draft), encoding="utf-8")
    print(f"REVIEW PASS: wrote {args.output}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
'@ | Set-Content -Encoding utf8 prototype.py
```

### Run and review

```powershell
& $python .\prototype.py
"Exit code: $LASTEXITCODE"
```

```text
REVIEW PASS: wrote prototype.html
Exit code: 0
```

Open `prototype.html` in a browser, for example with `Invoke-Item .\prototype.html`. Expand **Request received** to see the conditional assignment message. Expand **No laptops available** to see the instruction to ask the borrowing desk about the waitlist. The panels simulate alternate outcomes and send no requests.

`mock_model_call` is a **stub**, a small replacement for a real model call. It combines fixed practice copy with the brief’s recovery message. The review step compares the returned state names with `required_states`. The script converts the approved draft into two expandable HTML panels. A reviewer still needs to check whether the wording makes sense to library members and whether the desk actually runs a waitlist.

## 4. Evidence

| Label | What the evidence covers |
| --- | --- |
| Author reported | Agarwal demonstrated the Trimly process and used a previously generated prototype to show the intended interactions. She described a review against the brief and a follow-on test phase. [Recording and review](https://www.youtube.com/watch?v=mm3gykmKbFA&t=3728s) |
| I ran this | With Python 3.12.11 and a mocked model call, the complete draft generated HTML with both panels and the recovery instruction. The success-only draft exited with code `1` and produced no `rejected.html`. Running the complete draft again passed. |
| Not tested | Live Claude Design or Codex generation for the example, browser interaction with the generated HTML, the one-time `uv` download, representative-user testing, and library inventory or booking integration. |

## 5. Realistic mistake and recovery

The `success-only` **fixture**, a deliberately prepared test response, contains just the **Request received** state. A visual review of that screen alone could miss that a member has no way forward when stock is empty.

```powershell
& $python .\prototype.py --fixture success-only --output rejected.html
"Exit code: $LASTEXITCODE"
Test-Path -LiteralPath .\rejected.html
```

```text
REVIEW FAIL: missing required state(s): unavailable
Exit code: 1
False
```

The check identifies the missing state before the script writes an HTML file. Ask for an unavailable state that explains what happened and directs the user to the borrowing desk, while retaining the request-received message. In the lab, use the complete fixture to simulate that revision. Open the refreshed file and verify both panels.

```powershell
& $python .\prototype.py --fixture complete
```

## 6. Practice

### Exercise 1. Turn a request into a checkable brief

A library manager asks you to add an option to extend a loan. Express the user goal, one required success state, one required failure state, and a question that must be answered before implementation.

<details>
<summary>Answer</summary>

**User goal** — A borrower with an active laptop loan wants to see whether they can keep it longer. **Success** — Once staff or the loan system approves the extension, show the new due date and time. **Failure** — If another member is waiting, show that the original due date still applies and explain how to contact the desk. **Open question** — What is the maximum extension, and can a borrower extend an already overdue loan?

</details>

### Exercise 2. Review an attractive but misleading screen

The prototype shows “Your laptop is reserved” as soon as the member files a request. The brief says that staff still need to confirm. Write a correction prompt and a browser acceptance check.

<details>
<summary>Answer</summary>

Ask the tool to replace the reservation claim with “Request received,” explain that staff confirmation is pending, and show how the member can check the request. In a browser, submit a synthetic request and verify that the next screen communicates pending status and contains no promise of a confirmed pickup. Check that you can reach and activate the request control with the keyboard.

</details>

### Beyond the demo. A campus study-room booking flow

Interview students about how they currently find rooms and ask staff how booking conflicts are resolved. Define what happens when a room becomes unavailable between selection and confirmation. Compare a time-first layout with a room-first layout, then prototype the conflict screen with a way to choose another time while retaining the original date and group size. Use sample schedules to verify that recovery path before connecting real availability.

## Sources and reuse

- The session credits Anshika Agarwal, Product Designer at Foolproof. DataCamp provides the recording and an index for its prompt pack and slides. This guide uses original prose, prompts, and lab code. [Public session page](https://www.datacamp.com/code-along/from-idea-to-brief-to-design-with-claude-design) · [Session resources](https://media.datacamp.com/cms/resources---from-idea-to-brief-to-design-with-claude-design.pdf)
- Agarwal mentions the community Awesome DESIGN.md collection and a Stripe-inspired reference for Trimly. VoltAgent’s repository carries an MIT license and describes its files as design analyses. The lab uses synthetic data and its own styles, so it requires no external dataset or brand assets. [Community repository](https://github.com/VoltAgent/awesome-design-md) · [MIT license](https://github.com/VoltAgent/awesome-design-md/blob/main/LICENSE)
- The lab uses Python’s standard library. The Python release page documents the pinned version, and the Astral docs show how to get a specific version with `uv` if needed. [Python 3.12.11 release](https://www.python.org/downloads/release/python-31211/) · [Astral’s Python installation guide](https://docs.astral.sh/uv/guides/install-python/)
- The workflow diagram uses Mermaid’s flowchart syntax. [Mermaid documentation](https://mermaid.js.org/syntax/flowchart.html)
