# AI Learning Plan and Progress

Last saved: November 16, 2026 (America/Edmonton)

Source: [AI Learning Plan](https://chatgpt.com/c/6af3faaf-412c-83e8-b1da-1596fd10ec60), reviewed alongside the local project files.

## Where I am now

I have built a working AI store support chatbot. It remembers the current conversation, clears it on request, answers supplied policy questions, acknowledges missing information, and passed the user's policy-conflict and capability checks.

**Next milestone: connect the local portfolio to the verified private GitHub repository and push the main branch.**

The saved `01-support-chatbot/app.py` contains an AI chatbot using the OpenAI Responses API and `gpt-6-luna`. The user confirmed saving the API key privately, adding API credits, and receiving real chatbot replies. The user also confirmed both live checks: follow-up questions use the earlier conversation, and starting a new conversation clears that history. The basic AI connection milestone is complete.

## My learning roadmap

The chat outlined these portfolio projects, in this order. The available chat history includes detailed instructions for the first project; the later projects are roadmap titles, with their detailed lessons still to be developed.

| Order | Project | Folder | Current status |
| --- | --- | --- | --- |
| 1 | AI customer support chatbot | `01-support-chatbot/` | Basic chatbot working and live memory/reset checks passed; support features next |
| 2 | RAG knowledge assistant | `02-rag-knowledge-assistant/` | Planned |
| 3 | AI workflow automation | `03-ai-workflow-automation/` | Planned |
| 4 | Enterprise AI integration | `04-enterprise-ai-integration/` | Planned |

Keep the projects together in `/Users/sarwatfarabee/ai-learning-portfolio`. Publishing the portfolio on GitHub was suggested for a later stage.

## Completed so far

- [x] Create the portfolio folder and `01-support-chatbot` project folder.
- [x] Upgrade from the older macOS Python version to Python 3.13.
- [x] Create and activate a virtual environment for the chatbot project.
- [x] Reach a working Python 3.13.18 environment, as recorded in the chat and local environment configuration.
- [x] Install Streamlit and the OpenAI library; user confirmed the app now receives real AI replies.
- [x] Create `01-support-chatbot/app.py` in VS Code.
- [x] Add a title, name input, and personalized greeting.
- [x] Launch the app with Streamlit and confirm it works in the browser (chat confirmation: “yes its working”).

### Concepts introduced

- A project folder keeps the code for one application together.
- A virtual environment holds the Python packages used by that project.
- `import streamlit as st` loads the web interface framework.
- `st.text_input()` accepts input from the user.
- `st.write()` displays a response.
- An f-string inserts a value, such as a name, into displayed text.

These concepts have been introduced through the first app; independent mastery has not been assessed.

## Next lesson: turn the greeting app into an AI chatbot

These steps track the lesson. The checklist below records the latest completion status; the descriptions preserve the original sequence.

1. **Set up API access.** Obtain an OpenAI API key and check the API account's billing/access before making a request. Do not paste the key into chat or into this progress file.
2. **Store the key locally.** Create `01-support-chatbot/.streamlit/secrets.toml` and store the key there as `OPENAI_API_KEY`. No secret file was present in the project file inventory when this record was saved.
3. **Exclude private and generated files from Git.** Before publishing, add ignore rules for `.venv/`, `.streamlit/secrets.toml`, and `__pycache__/`. The portfolio-level environment also needs to be excluded.
4. **Update `app.py`.** Replace the greeting interface with the chatbot implementation discussed in the chat: a chat input, displayed message history, an OpenAI client, an API request, a displayed answer, and a useful error message if the request fails. Confirm the currently available model before using the earlier example code.
5. **Run the updated app.** Send a message and confirm that an AI response appears.
6. **Check conversation context.** Ask about a login problem, then ask what problem was just mentioned. Confirm the app sends the message history and the answer refers to the earlier message.
7. **Continue with support features.** Once the basic chatbot works, improve its behavior and add customer support features with guided lessons.

### Completion checklist for this milestone

- [x] API access is configured (user confirmed replies after adding credits).
- [x] API key is stored privately (user confirmed saved).
- [x] Ignore rules are in place before publishing.
- [x] Chatbot code is saved in `app.py`.
- [x] First AI response is displayed successfully (user confirmed).
- [x] Follow-up question uses conversation history (user confirmed).
- [x] Starting a new conversation clears history (user confirmed).
- [x] I can explain why earlier messages are sent: user explained that this lets the chatbot remember the conversation and understand the next question.
- [ ] I can explain the full flow: browser input → Python request → AI response → displayed answer.

Conversation history in Streamlit session state is session-based. Saving this progress document is separate from storing chatbot conversations permanently.

## How to reopen the current project

Open `/Users/sarwatfarabee/ai-learning-portfolio/01-support-chatbot` in VS Code, then run these commands in its terminal:

```bash
cd /Users/sarwatfarabee/ai-learning-portfolio/01-support-chatbot
source .venv/bin/activate
python -m streamlit run app.py
```

Use the local browser address printed by Streamlit, usually `http://localhost:8501`.

## Project notes

- There are two virtual environments: one at the portfolio root and one inside `01-support-chatbot`. The chat recommended using the project-level environment for now and considering cleanup later. Neither has been removed.
- Only the first project folder is currently present; it now contains the chatbot implementation. The other three folders are planned.
- This record distinguishes completed work from instructions that were only proposed. The app was not relaunched or changed while saving this document.

## Session log

| Saved on | Progress recorded | Resume from |
| --- | --- | --- |
| November 11, 2026 | Python setup and virtual environment complete; first Streamlit greeting app created and reported working; AI integration instructions received | Set up private API access, then connect the chatbot and verify its first response |
| November 16, 2026 | User confirmed API key created. Added portfolio ignore rules and a local secrets file with a placeholder; no real key was read or saved by the assistant. | Replace the placeholder privately in VS Code and save; then add chatbot code and verify API access |
| November 16, 2026 | User confirmed key saved. Added chatbot interface, Responses API request, conversation history, new-conversation button, and error handling. Local checks with a simulated API client passed; no paid request made. | Launch the app and send the first message; then test a follow-up question |
| November 16, 2026 | User ran the chatbot; OpenAI returned a usage/rate limit. First successful reply remains unverified. Updated the app to distinguish quota/billing limits from temporary request limits; checked both main paths using simulated errors. | Retry once with the updated app to identify the category, then check API credits/limits if needed |
| November 16, 2026 | Updated app reported API quota unavailable. User checked API billing and confirmed a $0 credit balance. First successful AI reply is still pending. | User can add API credits if they choose; once the balance updates, retry one message in the chatbot |
| November 16, 2026 | User added API credits and confirmed the chatbot is replying. First real AI response milestone complete. | Test conversation context with two related messages in the same session, then check that starting a new conversation clears the history |
| November 16, 2026 | User confirmed both live checks work: the bot recalls earlier details in the same conversation and clears them when starting a new conversation. Basic chatbot integration milestone complete. | Review how session state, the API request, and the reply display work; then add customer support features |
| November 16, 2026 | User explained the purpose of conversation history and chose the fictional online store example. Added instructions for 30-day returns, receipt/order number requirement, and refunds within 5–7 business days after receiving the return. Added guidance to acknowledge missing policies and avoid claiming real actions. | Start a new conversation and test return policy, refund timing, and an unspecified shipping policy; live results pending |
| November 16, 2026 | User confirmed all three store tests passed: return requirements, refund timing, and acknowledging that the shipping policy is unspecified. | Test policy conflicts, attempts to override instructions, and requests to issue a refund; results pending |
| November 16, 2026 | User confirmed all three policy-conflict/capability checks passed. Moved the existing three policies into store-policies.md; the app now reads that file and includes it with each request. This sends the whole small document; it does not yet search a document collection. | Add a fictional support-hours fact to the policy file, save, rerun the app, start a new conversation, and ask about support hours; live result pending |
| November 16, 2026 | User added fictional support hours to the policy file and confirmed the chatbot answered with those hours. Updating knowledge without editing Python is verified. | Add a View store policies expander in app.py and verify it displays the policy document; exercise assigned, not yet implemented |
| November 16, 2026 | User confirmed the policy viewer appears correctly after editing Python. Added README.md with setup, behavior, and completed checks, plus requirements.txt listing the installed direct dependencies. | Review the README and explain the purpose of requirements.txt; then choose a next project milestone |
| November 16, 2026 | User correctly explained that requirements.txt lists dependencies and store-policies.md supplies business facts. Git is installed, but the portfolio is not yet a Git repository. The portfolio ignore file includes the API key file and virtual environments. | Run git init at the portfolio root and verify the key file is ignored; then create the first local commit |
| November 16, 2026 | User initialized Git and confirmed the secret file is ignored. Local checks also confirmed both virtual environments are ignored. No files are staged yet. | Stage the intended project files, review the staged filenames, and commit the first working chatbot checkpoint |
| November 16, 2026 | User confirmed the first Git commit succeeded. The working store chatbot now has a local version checkpoint. | Create a GitHub backup if desired, deciding private versus public visibility before uploading; then move toward the RAG knowledge assistant project |
| November 16, 2026 | User chose private visibility for the GitHub backup. Connected GitHub username is sarwat1234. No remote is configured; repository creation and upload are pending. | Create an empty private ai-learning-portfolio repository under sarwat1234, without initializing README, ignore rules, or a license; then connect the local repository |
| November 16, 2026 | User created sarwat1234/ai-learning-portfolio. GitHub confirms private visibility and an empty repository. Local branch is main, no remote exists, and the secret file remains ignored. | Commit the updated progress file, add the GitHub origin, and push main; upload success not yet confirmed |

### Update after each learning session

Add a dated entry with:

- What I completed and how I checked it.
- What I learned or still need explained.
- Any error or blocker, without secrets.
- The exact next step.

Mark checklist items complete only after they have been confirmed.

## Prompt to continue in a future chat

“Read `/Users/sarwatfarabee/ai-learning-portfolio/AI-LEARNING-PLAN-AND-PROGRESS.md` and check the current project files. Continue teaching me step by step from the next unfinished milestone. My first Streamlit greeting app works, and I am ready to connect it to an AI model. Update this progress file after we confirm each milestone.”

This file is the saved record to use in future sessions; a new chat should read it before continuing.
