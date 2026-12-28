# AI HOT Daily → Feishu Bot

[简体中文](README.md) | [English](README.en.md)

Automatically pushes the daily [AI HOT](https://aihot.news) AI news digest to a Feishu (Lark) group chat every day at 09:00 CST (UTC+8) via GitHub Actions, with an extra 3-day weekend roundup every Monday.

Topics covered: model releases, product updates, industry news, research papers, and practical tips.

## Setup

### 1. Create a Feishu Custom Bot

Open the target Feishu group → Group Settings → **Bots** → **Add Bot** → select **Custom Bot**, then copy the Webhook URL.

> The Webhook URL looks like `https://open.feishu.cn/open-apis/bot/v2/hook/xxxxx`. Do not enable IP allowlisting, because GitHub Actions runner IPs are dynamic.

### 2. Fork This Repository

Click **Fork** in the top-right corner to copy this repository under your GitHub account.

### 3. Add the Repository Secret

In your forked repository, go to **Settings → Secrets and variables → Actions → New repository secret**:

- **Name**: `FEISHU_WEBHOOK_URL`
- **Secret**: The Feishu Webhook URL copied in Step 1

### 4. Verify

Open the **Actions** tab in your forked repository, select the **"AI HOT 日报推送"** workflow, and click **Run workflow** to trigger a manual test run.

---

Once verified, the workflow will automatically push the daily digest every morning at 09:00 CST (UTC+8).
