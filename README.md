# 🔄 AI Content Repurposing Automation

> **A production-grade n8n workflow that transforms long-form YouTube videos into engaging Twitter threads with AI, human review, and enterprise-grade error handling.**  
> Built with **n8n**, **Airtable**, **OpenAI**, **RapidAPI**, and **Upload-Post**.

---

## 🎥 Demo
[🎥 Watch the 3-Minute Demo](https://drive.google.com/file/d/1m-P1GpPmLHIeX323Vk_eEFSra00PKpzL/view?usp=sharing)
> *Click to watch the full workflow: YouTube → AI → Twitter → Slack.*

---

## 🚀 Business Value
| Feature | Impact |
| :--- | :--- |
| **Automated Content Repurposing** | Turn 22-minute YouTube videos into viral Twitter threads in minutes. |
| **Human-in-the-Loop Quality Control** | AI drafts are reviewed before publishing, ensuring brand safety. |
| **Zero Manual Transcription** | Whisper API handles transcription; no manual typing required. |
| **Production-Grade Reliability** | Centralized error handling with Slack alerts and retry capability. |
| **Cost-Effective Scaling** | Optimized for free tiers; ~$0.01 per video processed. |
| **Multi-Platform Ready** | Architecture supports Twitter, LinkedIn, Instagram via Upload-Post. |

---

## 🏗️ Architecture

*   **YouTube API:** Metadata retrieval and video validation.
*   **RapidAPI (youtube-info-download-api):** Async audio extraction with progress polling.
*   **OpenAI:** Whisper for transcription, GPT-4o-mini for viral script generation.
*   **n8n:** Workflow orchestration, error handling, and state management.
*   **Airtable:** Database for state tracking (`Ready` → `Processing` → `Needs Review` → `Upload` → `Published`), draft storage, and error logging.
*   **Upload-Post:** Social media posting via free-tier API (Twitter/X support).
*   **Slack:** Real-time alerts for review requests, success confirmations, and error reports.

---

## ✨ Key Features
### 🤖 AI-Powered Repurposing
- **Smart Transcription:** Whisper converts audio to text with high accuracy.
- **Viral Script Generation:** GPT-4o-mini creates hooks, scripts, captions, and visual directions optimized for engagement.
- **Context-Aware Prompts:** AI receives video title, duration, and transcript for relevant output.

### 👤 Human-in-the-Loop Governance
- **Draft Review:** AI-generated drafts saved to Airtable with `Needs Review` status.
- **One-Click Approval:** Change status to `Upload` to trigger publishing workflow.
- **Error Recovery:** Failed records marked with `Error` status and detailed messages; reset to retry.

### 🛡️ Production Reliability
- **Centralized Error Handling:** All API failures route to a Merge node → Airtable error logging → Slack alert.
- **Failed Node Tagging:** Each error branch tags `failedNode` for precise debugging.
- **Loop Safety:** One failure doesn't block other videos in the batch.
- **Retry Capability:** Fix the issue, reset status, and reprocess automatically.

### 📦 Operational Excellence
- **State Management:** Airtable tracks workflow progress across two workflows.
- **Real-Time Notifications:** Slack alerts for review requests, publishing success, and errors.
- **Cost Monitoring:** Optimized queries and free-tier usage keep costs minimal.

---

## 🛠️ Tech Stack
| Component | Tool | Purpose |
|-----------|------|---------|
| **Orchestration** | n8n Cloud | Workflow automation, error handling, state management |
| **Database** | Airtable | State tracking, draft storage, error logging, review interface |
| **AI Models** | OpenAI | Whisper (transcription), GPT-4o-mini (script generation) |
| **Video Source** | YouTube API | Metadata retrieval, video validation |
| **Audio Download** | RapidAPI | Async audio extraction via `youtube-info-download-api` |
| **Social Posting** | Upload-Post | Twitter/X posting with free-tier support |
| **Notifications** | Slack | Real-time alerts for review, success, and errors |
| **Language** | JavaScript | Code nodes for URL extraction, JSON parsing, error tagging |

---

## 📋 Prerequisites & Airtable Schema
### Accounts & APIs
- [n8n Cloud](https://n8n.io) account
- [Airtable](https://airtable.com) account with base setup
- [OpenAI](https://platform.openai.com) API key
- [YouTube](https://developers.google.com/youtube) API credentials
- [RapidAPI](https://rapidapi.com) account with `youtube-info-download-api` subscription
- [Upload-Post](https://upload-post.com) account with Twitter connected
- [Slack](https://slack.com) workspace with incoming webhook or OAuth app

### Airtable Schema (`Videos` Table)
| Field Name | Type | Description |
|------------|------|-------------|
| `YouTube URL` | URL | Input video link |
| `Status` | Single Select | `Ready`, `Processing`, `Needs Review`, `Upload`, `Publishing`, `Published`, `Error` |
| `Title` | Single Line Text | Video title (auto-filled) |
| `Twitter Hook` | Long Text | AI-generated hook |
| `Twitter Script` | Long Text | AI-generated script |
| `Twitter Caption` | Long Text | AI-generated caption with hashtags |
| `Twitter Post URL` | URL | Link to published tweet |
| `Error Message` | Long Text | Error details for debugging |
| `Failed Node` | Single Line Text | Node where error occurred (for debugging) |
| `Last Updated` | Last Modified | Auto-tracking |

---

## 🛡️ Error Handling Strategy
This workflow implements a **centralized error handling pattern** to ensure reliability:

### Pattern
[Risky Node] → (Error Output) → [Set: Failed Node] → [Merge: Error Handler] → [Airtable: Set Error] → [Slack: Alert]


### Key Features
- **Failed Node Tagging:** Each error branch uses a Set node to tag `failedNode`, enabling precise debugging.
- **Centralized Handler:** All errors route to a Merge node for consistent logging and alerting.
- **State Preservation:** `recordId` and context are preserved through error branches.
- **Retry Capability:** Failed records are marked as `Error` with details; resetting status to `Ready`/`Upload` allows retry.
- **Loop Safety:** Errors inside loops don't block other items; the loop continues processing.

### Error Recovery
1. Check Airtable `Error Message` and `Failed Node` fields.
2. Review Slack alert for details.
3. Fix the issue (e.g., API quota, invalid URL).
4. Reset `Status` to `Ready` or `Upload` to retry.

---

## 💰 Cost Analysis
| Service | Cost per Video | Monthly Cost (60 videos) |
|---------|---------------|--------------------------|
| **OpenAI Whisper** | ~$0.006/min | ~$8.00 (for 22min avg) |
| **OpenAI GPT-4o-mini** | ~$0.001 | ~$0.06 |
| **RapidAPI** | Free tier | $0 (within limits) |
| **Upload-Post** | Free tier | $0 (10 posts/month) |
| **n8n Cloud** | Included | - |
| **Total** | **~$0.01** | **~$8.06** |

> **Note:** Costs can be reduced further by using YouTube captions when available. Upload-Post free tier is sufficient for demo; production may require paid plan.

---

## 📂 Workflows
- [`n8n Repurposing Workflow.json`](./workflows/n8n-repurposing-workflow.json) - Workflow A: YouTube → AI → Airtable draft → Slack review.
- [`Twitter Upload Workflow.json`](./workflows/twitter-upload-workflow.json) - Workflow B: Airtable upload → Twitter post → Airtable published → Slack confirmation.

---

## 🚀 Setup
See [SETUP.md](./docs/SETUP.md) for detailed installation and configuration instructions.

---

## 🔧 Troubleshooting
### Twitter 403 Error
**Issue:** `Tweet creation failed (403): You are not permitted to perform this action.`  
**Cause:** Twitter Free API doesn't support `X Long Text as Single Post`.  
**Fix:** Disable `X Long Text as Single Post` in Upload-Post node configuration.

### Invalid YouTube URL
**Issue:** Workflow marks record as `Error` with "Invalid YouTube URL format".  
**Fix:** Ensure URL is valid and accessible. The workflow handles all standard formats (`youtube.com`, `youtu.be`, `shorts`, etc.).

### Silent Failures
**Issue:** Some nodes return empty data instead of errors.  
**Fix:** Workflow includes `If` nodes to catch silent failures (e.g., `Get a video` returns no data) and route to error handler.

---

## 🚀 Future Improvements
- [ ] Add thread splitting logic for long scripts.
- [ ] Implement analytics tracking (likes, retweets) via Twitter API.
- [ ] Extend to LinkedIn/Instagram using Upload-Post multi-platform support.
- [ ] Add video thumbnail attachment to tweets.
- [ ] Implement idempotency checks to prevent duplicate posts.

---

## 👤 Author
**Kevyn Alojepan**  
Computer Science Graduate | AI Automation Engineer  
📧 [kevynalojepan@gmail.com](mailto:kevynalojepan@gmail.com)  
🔗 [LinkedIn](https://linkedin.com/in/kevyn-alojepan-ba52a5236/)

---

## 🙏 Acknowledgments
- n8n community for workflow best practices and error handling patterns.
- Upload-Post for reliable social media API with free-tier support.
- OpenAI for powerful AI models (Whisper, GPT-4o-mini).
- RapidAPI for flexible YouTube audio extraction.
- Airtable for flexible database and review interface.
