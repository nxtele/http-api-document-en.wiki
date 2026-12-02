# User Guide

## Sign in

Open [https://nxbot.nxcloud.com/#/login](https://nxbot.nxcloud.com/#/login) and enter the account and password provided by NXcloud.

![login-1](/images/login-1.png)

## Script management

1. Select **Script Management → Add**, complete the template information, and select **Confirm**.

![procedure-1](/images/procedure-1.png)

2. After creating the template, select **Edit** to open its editor.

![procedure-2](/images/procedure-2.png)

3. Build the main outbound call flow by dragging nodes into place. Branches between parent and child nodes can handle different customer replies and question-and-answer scenarios.

<div style="margin-bottom: 16px">
  <p><b>Start node</b>: The opening line of the bot's outbound call.</p>
  <img src="/images/procedure-3-1.png" alt="Start node settings in the outbound call flow" />
  <p><b>Task node</b>: The bot's response after the customer replies to the opening line. Add as many task nodes as needed for different replies.</p>
  <img src="/images/procedure-3-2.png" alt="Task node settings in the outbound call flow" />
  <p><b>End node</b>: The bot's closing line based on the customer's reply. Each closing line corresponds to a task node.</p>
  <img src="/images/procedure-3-3.png" alt="End node settings in the outbound call flow" />
</div>

![procedure-3-4](/images/procedure-3-4.png)

4. Select a node or branch to open a text box on the right and edit its content.

<div style="display: flex; align-items: center; margin-bottom: 16px">
  <img src="/images/procedure-4-1.png" alt="Send SMS from a script node" />
  <p style="padding-left: 40px">You can also set <b>Send SMS</b> on each node and branch. When a customer triggers it, they receive the corresponding SMS. Set SMS content under <b>Home → SMS Templates</b>.</p>
</div>

![procedure-4-2](/images/procedure-4-2.png)

5. Business Q&A.

![procedure-5](/images/procedure-5.png)

- Business Q&A supplements the main flow by matching customer questions and returning preset answers. Select **Add** to configure the **Node Name**, **Question**, and **Answer** in the text box on the right. To express several ways of asking one question, separate them with two hash signs (`##`).
- Enable **Silence: Jump to Main Flow** to set the number of seconds of customer silence before jumping to the main flow. Choose whether to return to the **Original Node** or move to an **End Node**. You can also add introductory wording before returning to the main flow.
- Enable **Reject Repeated Loops** to prevent endless repeated questions. Set the maximum number of repetitions and a node to jump to when that limit is reached.
- Enable **Reject Repeated Loops** to prevent endless repeated questions. Set the maximum number of repetitions and a node to jump to when that limit is reached.
- Under **Other Settings → Send SMS**, configure an SMS to send when a customer triggers the node. First configure an SMS template under **Sidebar Settings → SMS Settings**.

6. General dialog supplements the rules of the main flow for common questions.

<div style="display: flex; align-items: center; margin-bottom: 16px">
  <img src="/images/procedure-6-1.png" alt="General dialog rule settings" style="width: 30%" />
  <p style="padding-left: 40px">For example, when the customer says a <b>keyword</b> or expresses an intent, the bot can <b>hang up</b> or <b>return to a node in the main flow</b>.</p>
</div>

![procedure-6-2](/images/procedure-6-2.png)

7. Variables represent values such as **name**, **gender**, **amount**, and **number**.

<div style="display: flex; align-items: center; margin-bottom: 16px">
  <img src="/images/procedure-7-1.png" alt="Script variable settings" style="width: 30%" />
  <p style="padding-left: 40px">Set personalized customer information as <b>variables</b> so the bot can substitute customer attributes, such as an outstanding balance. Supply variable values in the Excel file when importing a task.</p>
</div>

![procedure-7-2](/images/procedure-7-2.png)

8. **Recording Upload** contains the bot's lines for each main-flow node and the bot's answers in Business Q&A.

<div style="display: flex; align-items: center; margin-bottom: 16px">
  <img src="/images/procedure-8-1.png" alt="Script recording upload" />
  <p style="padding-left: 40px">Upload a recording for each line (WAV is currently supported), or use <b>TTS (text-to-speech)</b> to generate speech automatically.</p>
</div>

![procedure-8-2](/images/procedure-8-2.png)

9. Intent tags describe customer intent and must be configured in advance.

<div style="display: flex; align-items: center; margin-bottom: 16px">
  <img src="/images/procedure-9-1.png" alt="Customer intent tag settings" />
  <p style="padding-left: 40px">An intent may be inferred when the customer triggers a particular main-flow node or a combination of conditions.</p>
</div>

![procedure-9-2](/images/procedure-9-2.png)

10. The **Test Set** page lets you enter questions and expected answers, compare them with the NLP results, and assess the bot's behavior.

![procedure-10](/images/procedure-10.png)

11. General settings:

- **Interruption Rules**: Set how many characters the bot must speak before the customer may interrupt, and the minimum interval between interruptions.

![procedure-11-1](/images/procedure-11-1.png)

- **Silence Duration and Count**: Set how many seconds without customer speech count as silence. You can also set the maximum silence count and a reply for each instance; the number of replies must match the count. The bot hangs up when the limit is exceeded.

![procedure-11-2](/images/procedure-11-2.png)

- **Ignorable Nodes**: For each main-flow node except end nodes, configure responses that can be ignored because they are unimportant or unrelated to the purpose of the outbound call.

![procedure-11-3](/images/procedure-11-3.png)

- **Guidance After an Ignored Node**: Configure guidance to return to the main flow after a node is ignored. Guidance appears at random; leave it blank for no guidance.

![procedure-11-4](/images/procedure-11-4.png)

- **Uninterruptible Nodes**: Configure nodes that customer-triggered keywords cannot interrupt while they are running.

![procedure-11-5](/images/procedure-11-5.png)

12. Calling strategy.

![procedure-12](/images/procedure-12.png)

**Features:**

- Multiple call rounds.
- Filter by tag.
- Call at a specified time.

**Examples:**

- Retry calls that did not connect in the first round after three hours.
- Call again at 15:00 for customers who refused or were busy in the second round.

## SMS templates

1. Select **SMS Module → Add**, then set the SMS name and content.

<div style="margin-bottom: 16px">
    <p>SMS templates are used under <b>Script Management → Business Q&A → Other Settings</b> and <b>General Dialog → Other Settings</b>, and when an SMS needs to be sent after an outbound call. The corresponding template is sent automatically when a customer triggers a node.</p>
    <p>Select an SMS template and add a new template. SMS template variables come from variables in the script template. To include SMS variables, first select the script template and enter variable names that already exist in it.</p>
</div>

![template-1](/images/template-1.png)

2. Create a task in Smart Marketing to open the task form. Set its name, template, launch mode, time zone, calling cycle and time, automatic redial, maximum call count, description, and post-call SMS settings.

![template-2-1](/images/template-2-1.png)

![template-2-2](/images/template-2-2.png)

## Smart Marketing

1. Create a task: **Smart Marketing → New Task → Complete Task Information → Confirm**.

![marketing-1](/images/marketing-1.png)

2. Import one contact: **Select Task → Import → Import Single Contact → Complete Information → Confirm**.

![marketing-2](/images/marketing-2.png)

3. Import contacts in bulk: **Select Task → Import → Bulk Contact Import → Download Import Template → Fill In Template → Import → Confirm**.

![marketing-3](/images/marketing-3.png)

4. View call records: **Completed → Customer Name** opens the outbound voice call record list.

![marketing-4](/images/marketing-4.png)

5. View call record details: **Completed → Customer Name → Call Record → Details**. Review detailed records, replay customer recordings, and analyze customer profiles for follow-up.

![marketing-5](/images/marketing-5.png)

## Data Operations

1. Search operations data by date and customer name to see outbound call trends and details.

![operating-1](/images/operating-1.png)

## Billing

1. Select **Billing** to view individual charges.

![fee-1](/images/fee-1.png)
