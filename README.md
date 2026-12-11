# n8n setup guide

Set up n8n, run your first workflow, and build the bookshop example from the Reel. Start with the draft exercise to see how data moves between nodes. Then send a question to a webhook and watch the reply come back.

[Setup](#get-n8n-running) · [First workflow](#1-run-the-workflow-once) · [Bookshop webhook](#optional-lab-build-a-bookshop-webhook) · [Course chapters](#course-chapters-to-use-when-you-get-stuck)

Both starter files use built-in nodes and sample data. You can do these exercises without a ChatGPT subscription, model API key or connected app.

## Get n8n running

Already have an n8n editor open? Go straight to [the first workflow](#1-run-the-workflow-once).

### Windows local setup

1. Install [Node.js 24](https://nodejs.org/en/download) with npm. Open a **new PowerShell window** and run `node --version`. Look for a version beginning with `v24.`.
2. Run the two lines below. The first launch can take a few minutes while npm downloads n8n.

   ```powershell
   $env:N8N_LISTEN_ADDRESS = '127.0.0.1'
   npx.cmd --yes n8n@2.50.8 start
   ```

3. When PowerShell says the editor is accessible, open [http://localhost:5678](http://localhost:5678/) on that computer. Create the local owner account when prompted.
4. Keep PowerShell open while practising. Press **Ctrl+C** to stop n8n. Run the same two lines when you want to reopen it. The default Windows setup keeps your data in `%USERPROFILE%\.n8n`.

This is the Windows setup used for the kit. n8n 2.50.8 is the tested version, and npm installs the 2.x line. For a current 3.x installation, use the [official Docker Compose setup](https://docs.n8n.io/deploy/host-n8n/install-options/install-using-docker-compose.md). For macOS or Linux, see the [official install options](https://docs.n8n.io/deploy/host-n8n/install-options.md). [n8n npm documentation](https://docs.n8n.io/deploy/host-n8n/install-options/install-with-npm.md)

## 1. Run the workflow once

**Goal** · Follow one piece of data from the trigger to the output.

1. Create a new workflow in n8n. Open the workflow menu and choose **Import → From file**. Some versions show **Import from File** directly.
2. Select [content-repurposer.json](content-repurposer.json), then click **Execute**.
3. Follow the highlighted connections. Double-click the **Format drafts for review** node and look at its output. Switch to **JSON** if you want a clearer view of the field names.

**Check** · One item reaches the final node. It contains `status: needs_review`, `linkedinDraft` and `shortVideoOutline`. Both drafts contain the title you entered. An item here means one record, which can carry several fields.

## 2. Trace an input field

**Goal** · Find the place where a value is defined and the place where it is used.

Open **Enter source notes** and change only the title. Run the workflow again. Compare the node’s **Output** with the final node’s **Input**. In the draft expression, `{{ $json.title }}` reads the title on the current item. The starter also trims the title to remove surrounding spaces.

**Check** · Your new title appears in the LinkedIn draft and the opening line of the Reel outline. The main point and example stay the same.

## 3. Break the input on purpose

**Goal** · Predict a branch, then verify it by reading the run.

Before clicking Execute, predict where the item will go when the example is empty. Try the following cases and record which final node ran. Restore the sample notes afterward.

| Change | Expected last node | Expected status |
| --- | --- | --- |
| Keep the sample title, point and example | Format drafts for review | `needs_review` |
| Clear the example | Return missing input message | `needs_input` |
| Enter only spaces in the example | Return missing input message | `needs_input` |
| Restore a concrete example | Format drafts for review | `needs_review` |

**Debugging habit** · Start at the first node where the data differs from what you expected. Inspect its input, parameter values and output. A run that returns `needs_input` is a successful execution of the review branch.

## 4. Rebuild the idea for another job

**Goal** · Apply the pattern with your own inputs.

1. In a fresh workflow, connect **Manual Trigger** → **Edit Fields** → **If**. In **Edit Fields**, set three string fields named `question`, `sourceExcerpt` and `sourceUrl`.
2. In **If**, add three **String → is not empty** conditions and combine them with **And**. Use expressions such as `{{ ($json.sourceExcerpt ?? '').trim() }}` to treat spaces as empty. Repeat with each field name.
3. Connect the true and false outputs to separate **Edit Fields** nodes. Give the first a `status` field of `ready_for_review` and the second `needs_source`. Turn on **Include Other Input Fields** in both so the next person can see the original notes.

**Check** · Try “How high is Chư Nâm?” with the short excerpt “Cách mực nước biển 1.472 m, ngọn núi Chư Nâm” and the [Biển Hồ visitor guide](https://bienho.gialai.gov.vn/thong-bao-van-ban-moi/gioi-thieu-diem-van-hoa-du-lich-tren-dia-ban-xa-bien-ho.html) as the source. Then ask “Is there a tour this Saturday?” and clear the evidence fields. Verify that the two entries land in different branches. A complete record is ready for a person to read and verify.

**Stretch** · Use an [n8n Form Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.formtrigger) to collect the same fields into a new workflow. Test the form with its **Test URL**. Save reviewable entries in an [n8n Data Table](https://docs.n8n.io/build/work-with-data/data-tables.md), then submit the same sample cases again.

## Where ChatGPT fits

ChatGPT is useful for exploring ideas, refining a draft and asking follow-up questions. It also offers scheduled tasks and eligible event-triggered tasks. n8n gives you a canvas for arranging app actions, routing records and inspecting what each step received and returned. These exercises use fixed logic. If you later add an OpenAI API call, OpenAI API billing is separate from your ChatGPT subscription. [ChatGPT tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) · [OpenAI billing](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)

## Optional lab: Build a bookshop webhook

This fictional bookshop answers questions containing “Saturday” with its Saturday opening hours. Other questions follow a review branch. The replies come from two fixed responses so you can test how a website-style request reaches n8n and gets an answer back.

1. Create a fresh workflow and use **Import → From file** to open [bookshop-webhook.json](bookshop-webhook.json). Save the draft.
2. Open **Receive a bookshop question**. Copy its **Test URL**, then select **Listen for test event**.
3. In a second PowerShell window, paste the command below. Replace the placeholder with the Test URL from your node.

   ```powershell
   $url = 'PASTE_YOUR_TEST_URL_HERE'
   $body = @{ question = 'What time do you open on Saturday?' } | ConvertTo-Json -Compress
   $body | curl.exe --noproxy 'localhost,127.0.0.1' -sS -H 'Content-Type: application/json' --data-binary '@-' $url
   ```

   If you use another HTTP client, send a **POST** request with the header `Content-Type: application/json` and the body `{"question":"What time do you open on Saturday?"}`.

4. Check the response below. In n8n, open the Webhook node’s **Output** and find your original question under `body.question`. The If node shows which reply was selected.

   ```json
   {"status":"answered","answer":"We open at 10 am on Saturdays."}
   ```

5. Select **Listen for test event** again, change the question to `What about Sunday?`, and resend. This time the response should say `needs_review`. The demo uses a single decision for each request.

If the request returns **404**, copy the **Test URL** again and check that the node is still listening. In local mode, `localhost` refers to the computer running n8n.

To build on this pattern, put a model step before a reply node and map the model output into the response. A website chat interface can send a question and display the answer. Use the Test URL for practice. A live site needs a reachable production endpoint, a published workflow and an access policy suited to the site. [Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook) · [Respond to Webhook](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.respondtowebhook)

The free Community Edition runs on infrastructure you maintain. n8n Cloud is a paid hosted option with execution allowances. n8n’s AI nodes use LangChain’s JavaScript framework. LangGraph is a code-first option when you want to define the chatbot’s state and control flow yourself. [Self-hosting](https://docs.n8n.io/deploy/host-n8n.md) · [n8n pricing](https://n8n.io/pricing/) · [LangChain in n8n](https://docs.n8n.io/build/integrate-ai/langchain-in-n8n.md) · [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)

## Course chapters to use when you get stuck

The links jump to the relevant parts of GenAI Unplugged’s n8n course. The exercises above use an original practice workflow.

| I want to understand… | Jump to |
| --- | --- |
| Triggers, action nodes and a first multi-step workflow | [First workflow · 1:16:03](https://www.youtube.com/watch?v=PZUVLI0YSq4&t=4563s) |
| Why data arrives as items with named fields | [JSON, lists and items · 1:45:58](https://www.youtube.com/watch?v=PZUVLI0YSq4&t=6358s) |
| How an external app starts a workflow | [Forms and webhooks · 3:13:22](https://www.youtube.com/watch?v=PZUVLI0YSq4&t=11602s) |
| How true and false paths work | [If/Else logic · 3:36:36](https://www.youtube.com/watch?v=PZUVLI0YSq4&t=12996s) |
| How to inspect and isolate a problem | [Debugging · 4:07:03](https://www.youtube.com/watch?v=PZUVLI0YSq4&t=14823s) |
| How one email becomes one item per attachment | [Gmail attachments to Drive · 5:34:18](https://www.youtube.com/watch?v=PZUVLI0YSq4&t=20058s) |
| How the same idea becomes a bigger content workflow | [Social media repurposer · 9:16:12](https://www.youtube.com/watch?v=PZUVLI0YSq4&t=33372s) |

The build-and-check teaching structure is inspired by [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch), particularly its [evaluation lesson](https://aiengineeringfromscratch.com/learn/llm-engineering/evaluation). Start from a problem, build the smallest working version and keep example cases you can run again after each change.
