# AI Social Media Automation with n8n

Every morning at 9:00, this n8n workflow researches and writes three posts (LinkedIn, X and Instagram), sends each one to you on Telegram for approval, and saves the approved ones as drafts in Buffer.

It runs on free hosting plans, so your computer can stay off.

## How it works

```mermaid
flowchart LR
    A[Supabase cron<br/>or cron-job.org] -->|wakes| B[n8n on Render]
    B -->|9:00 AM| C[AI writes 3 posts<br/>OpenRouter]
    C --> D[Checks: source, date,<br/>length, repeats]
    D --> E{You approve<br/>on Telegram?}
    E -->|Yes| F[Draft saved in Buffer]
    E -->|No| G[Skipped]
```

- Drafts arrive **one at a time**. The next one is sent after you answer the current one.
- If the first Instagram search doesn't return a usable story, the workflow **tries once more** with a simpler search. If that fails too, Instagram is skipped for the day and Telegram tells you.
- Nothing is published automatically. Approved posts are saved as **drafts** in Buffer.
- If a run fails, a second workflow sends you an alert on Telegram.

## What you need

| Service | What it does | Cost |
|---|---|---|
| [Render](https://render.com) | Runs n8n | Free plan |
| [Supabase](https://supabase.com) | Stores n8n's data and wakes n8n each morning | Free plan |
| [cron-job.org](https://cron-job.org) | Backup way to wake n8n (optional) | Free |
| [Buffer](https://buffer.com) | Holds the approved drafts | Free plan |
| [Telegram](https://telegram.org) | Approve or reject buttons | Free |
| [OpenRouter](https://openrouter.ai) | The AI that writes the posts | **Pay per use** |

The workflow uses the `perplexity/sonar-pro` model because it can search the web. OpenRouter charges for each run, and an Instagram retry adds one more request, so add a small amount of credit and set a spending limit on your key.

## Files

| File | What it is |
|---|---|
| `workflows/ai-social-media-automation.json` | The main workflow |
| `workflows/error-alerts-to-telegram.json` | Sends a Telegram message if the main workflow fails |

Both work with **n8n 1.123.76**.

---

## Step 1: Create the database in Supabase

1. Sign up at [supabase.com](https://supabase.com) and create a **New project** named `n8n`.
2. Create a database password with **letters and numbers only**, and save it in a password manager.
3. Choose a region that Render also offers, such as **Southeast Asia (Singapore)**. You can't change the region later.
4. When the project is ready, click **Connect** at the top, then **Direct**, then **Session pooler**.
5. Note the **host** and **user**. You need them in Step 2.

Use the session pooler, not the direct connection. The direct connection uses IPv6 by default, which may not work from Render.

## Step 2: Run n8n on Render

1. Sign up at [render.com](https://render.com) and choose **New > Web Service > Existing Image**.
2. Enter this image address:

   ```
   docker.io/n8nio/n8n:1.123.76
   ```

3. Choose the **same region** as your Supabase project.
4. Choose the **Free** plan. Render may preselect a paid one, so check that the page shows **$0 / month**.
5. Under **Environment Variables**, click **Add from .env** and paste this. Replace the two values marked `YOUR_`.

   ```
   PORT=5678
   N8N_PORT=5678
   DB_TYPE=postgresdb
   DB_POSTGRESDB_HOST=YOUR_POOLER_HOST
   DB_POSTGRESDB_PORT=5432
   DB_POSTGRESDB_DATABASE=postgres
   DB_POSTGRESDB_USER=YOUR_POOLER_USER
   DB_POSTGRESDB_SCHEMA=n8n
   DB_POSTGRESDB_SSL_ENABLED=true
   DB_POSTGRESDB_SSL_REJECT_UNAUTHORIZED=false
   GENERIC_TIMEZONE=Asia/Kolkata
   TZ=Asia/Kolkata
   N8N_PROXY_HOPS=1
   N8N_DIAGNOSTICS_ENABLED=false
   N8N_TEMPLATES_ENABLED=false
   N8N_VERSION_NOTIFICATIONS_ENABLED=false
   N8N_PERSONALIZATION_ENABLED=false
   NODE_OPTIONS=--max-old-space-size=400
   DB_POSTGRESDB_PASSWORD=
   N8N_ENCRYPTION_KEY=
   ```

6. Fill in the last two in the form:
   - `DB_POSTGRESDB_PASSWORD`: your Supabase database password. Don't click **Generate** here.
   - `N8N_ENCRYPTION_KEY`: click **Generate**, then save a copy in your password manager. Without it, n8n can't open your saved accounts.
7. If you aren't in India, change both time zone values to yours, for example `Europe/Berlin`.
8. Click **Deploy web service** and wait until it says **Live**.
9. Copy your address from the top of the page. It looks like `https://your-app.onrender.com`.
10. Open **Environment > Edit**, add these two variables with your own address, then click **Save and deploy**:

    ```
    WEBHOOK_URL=https://your-app.onrender.com/
    N8N_EDITOR_BASE_URL=https://your-app.onrender.com/
    ```

11. Open your address and **create your login straight away**, because the first person to open it becomes the owner. Use a strong password, then turn on two-factor login in **Settings > Personal**.

If you see `Cannot GET /`, n8n is still starting. Wait a minute and refresh.

## Step 3: Get your keys

Keep these private. Enter them only in n8n, never in a file you upload to GitHub.

**Telegram**

1. In Telegram, open **@BotFather**, send `/newbot` and follow the steps. Copy the token.
2. Open your new bot and send it any message, so it's allowed to message you.
3. Open **@userinfobot** and send `/start`. It replies with your **chat ID**.

**OpenRouter**

Create a key at [openrouter.ai/keys](https://openrouter.ai/keys) and set a credit limit on it.

**Buffer**

1. Connect your LinkedIn, X and Instagram accounts in Buffer.
2. Create a key in [Settings > API](https://publish.buffer.com/settings/api).
3. Get your organization ID. Run this in a terminal with your own key:

   ```bash
   curl -X POST https://api.buffer.com \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_BUFFER_KEY" \
     -d '{"query":"query { account { organizations { id name } } }"}'
   ```

4. Use that ID to list your channel IDs. Save the `id` for each `service`:

   ```bash
   curl -X POST https://api.buffer.com \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer YOUR_BUFFER_KEY" \
     -d '{"query":"query { channels(input: { organizationId: \"YOUR_ORG_ID\" }) { id name service } }"}'
   ```

## Step 4: Import the workflows

Import each file into its **own** blank workflow, starting with the error alerts.

1. Click **+ > Workflow**, then **⋯ > Import from File** and choose `error-alerts-to-telegram.json`. Click **Save**.
2. Do the same with `ai-social-media-automation.json`.
3. In the main workflow, open **⋯ > Settings**. Set **Error Workflow** to **Error Alerts to Telegram** and save.

Leave the main workflow **Inactive** for now.

## Step 5: Add your own details

**Accounts**

| Step in the workflow | Account to create |
|---|---|
| OpenRouter Chat Model | Your OpenRouter key |
| Ask approval on Telegram, Report result, Report not published | Your Telegram bot token |
| Buffer createPost | Header Auth. Name: `Authorization`. Value: `Bearer YOUR_BUFFER_KEY` |
| Send a text message (error alerts workflow) | The same Telegram account |

**Telegram chat ID**

Replace `YOUR_TELEGRAM_CHAT_ID` with your chat ID in the **Chat ID** field of all four Telegram steps: three in the main workflow and one in the error alerts workflow.

**Buffer channels**

Open **Build Buffer Request** and put your channel IDs in this line:

```js
const CH = {"linkedin":"YOUR_LINKEDIN_CHANNEL_ID","twitter":"YOUR_TWITTER_CHANNEL_ID","instagram":"YOUR_INSTAGRAM_CHANNEL_ID"};
```

**Topics**

The prompts are in **Write LinkedIn**, **Write X**, **Write Instagram** and **Retry Instagram**. The LinkedIn and X prompts cover AI, science and technology. The two Instagram prompts cover cricket. Replace `@your_page` with your own page in **both** of them. If you change the topic, change it in both too. Keep the "Return ONLY valid JSON" part, because the next steps depend on it.

Click **Save** in both workflows.

## Step 6: Test it

1. In the main workflow, click **Execute workflow**.
2. Within a few minutes, the first draft should arrive on Telegram. Approve it.
3. You should get a "saved as draft" message, followed by the next draft.
4. Approve one and reject the other, to test both paths.
5. Check your drafts in Buffer and delete the test ones.

## Step 7: Wake n8n every morning

Render's free plan puts n8n to sleep after 15 minutes without visitors. A sleeping n8n can't start its own 9:00 timer, so something has to wake it first. There are two free ways to do this:

| | Option A: Supabase cron | Option B: cron-job.org |
|---|---|---|
| **Extra account** | No, you already have Supabase | Yes |
| **Setup** | A few lines of SQL | A web form |
| **Use it as** | The main method | A backup |

You only need one, but you can run both. They only open n8n's health page, so using both doesn't create duplicate posts.

### Option A: Supabase cron (recommended)

1. In Supabase, open **Database > Extensions** and turn on `pg_cron` and `pg_net`.
2. Open the **SQL Editor** and run this with your own address:

   ```sql
   select cron.schedule(
     'wake-n8n',
     '10,15,20 3 * * *',
     $$
     select net.http_get(
       url := 'https://your-app.onrender.com/healthz',
       timeout_milliseconds := 60000
     );
     $$
   );
   ```

**The schedule is in UTC.** `10,15,20 3 * * *` means 03:10, 03:15 and 03:20 UTC, which is 8:40, 8:45 and 8:50 AM in India. For another time zone, choose times 10 to 20 minutes before your 9:00 AM and convert them to UTC.

### Option B: cron-job.org

1. Sign up at [cron-job.org](https://cron-job.org) and click **Create cronjob**.
2. **Title:** `Wake n8n`
3. **URL:** `https://your-app.onrender.com/healthz`
4. Under **Execution schedule**, choose **Custom** and enter `*/5 8-9 * * *`. This calls n8n every 5 minutes from 8:00 to 9:55 AM.
5. Open the **Advanced** tab and set **Time zone** to yours, for example `Asia/Kolkata`. It may be set to UTC, which would wake n8n at the wrong time.
6. Go back to **Common** and check that **Next executions** shows 8:00 AM.
7. Click **Test run**. You should see `200 OK` if n8n is awake. Then click **Create**.

cron-job.org stops waiting after 30 seconds, and n8n can take longer than that to start. In our setup, its calls failed one morning and n8n stayed asleep, which is why Supabase is the main method here. If you use it, check **History** after the first morning.

### Test it while n8n is asleep

A test while n8n is already awake doesn't prove anything. Test one option at a time, so you know which one woke it.

**For Supabase:**

1. Close every n8n tab and wait at least 20 minutes.
2. Run this in the SQL Editor:

   ```sql
   select net.http_get(
     url := 'https://your-app.onrender.com/healthz',
     timeout_milliseconds := 60000
   );
   ```

3. Wait two or three minutes, then check your service's **Logs** in Render. You should see n8n starting up.
4. To see the replies Supabase received, run:

   ```sql
   select id, status_code, error_msg, created
   from net._http_response
   order by created desc
   limit 5;
   ```

The first request may time out while n8n starts. That's fine if a later one returns `200`.

**For cron-job.org:** wait until n8n has been closed for at least 20 minutes, open your job, click **Test run**, and check Render's **Logs** in the same way.

## Step 8: Turn it on

Switch the main workflow from **Inactive** to **Active**. The error alerts workflow can stay inactive, because n8n runs it automatically when the main one fails.

If you also run this workflow on another computer, turn that one off, or you'll get every draft twice.

---

## Changing things later

| To change | Do this |
|---|---|
| Posting time | Edit **Schedule Trigger**, then move the wake-up times to match |
| Publish instead of saving drafts | In **Build Buffer Request**, set `DRAFT_ONLY = false`. Approved posts are then scheduled about 2 minutes after you approve them |
| The AI model | Edit **OpenRouter Chat Model**. Choose one that can search the web |
| Stop the wake-up | Supabase: run `select cron.unschedule('wake-n8n');`. cron-job.org: click **Edit** and turn off **Enable job** |

## Troubleshooting

| Problem | Fix |
|---|---|
| Nothing happened at 9:00 | n8n was probably asleep. Repeat the test in Step 7 and check that the workflow is Active |
| `JavaScript heap out of memory` or "used over 512MB" | You're probably running n8n 2.x, which crashed on the free plan in our tests. Use the `1.123.76` image |
| You changed from n8n 2.x to 1.x and it won't start | Set `DB_POSTGRESDB_SCHEMA` to a new name, such as `n8n_v1`, so it gets a fresh set of tables |
| Steps show a **?** after importing | The file came from a newer n8n. In a copy of the JSON, change the `typeVersion` of `scheduleTrigger` to `1.3` and of each `chainLlm` step to `1.7`, then import it again |
| `Bad Request: message text is empty` in **Report result** | Use the text shown below this table |
| Only one draft arrived | Answer it. The others wait their turn |
| The approval link is slow | n8n is waking up. Give it a minute or two |
| `INSTAGRAM: NOT READY` with "No suitable recent topic found" | Both searches came back without a usable story. Nothing is broken, and it runs again the next day |
| The Instagram image is a plain headline card | No large enough photo was found, so the workflow made a card instead. You can swap the image in Buffer before publishing |

Text for **Report result**:

```
Buffer: {{ $json.data?.createPost?.post ? 'saved as ' + ($json.data.createPost.post.status || 'sent') + ' (post ' + $json.data.createPost.post.id + ')' : 'did NOT accept the post: ' + JSON.stringify($json.errors || $json.data?.createPost || $json) }}
Platform: {{ $('Build Buffer Request').first().json.platform }}
```

## Good to know

- **n8n 1.x is supported only until 31 January 2027.** After that, don't count on security fixes. Version 2.x needs a server with more memory.
- **Free plans have limits.** Render gives each workspace 750 free hours a month, shared by all its free services. Supabase pauses free projects that have too little activity for a week.
- **Check every post before you publish it.** AI can get facts, dates and sources wrong.
- **Check image rights.** The prompts don't require a verified licence, so make sure you're allowed to use a picture before posting it.

## Before you share your own copy

An exported workflow doesn't include your keys, but it can include private IDs. Remove these from the JSON first:

- Telegram `chatId` values
- Buffer channel IDs in **Build Buffer Request**
- `credentials`, `webhookId`, `errorWorkflow` and `instanceId` entries

Never upload API keys, passwords or a `.env` file.
