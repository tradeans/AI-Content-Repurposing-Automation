# 🚀 Setup Guide

Follow this guide to configure and run the n8n Long-Form Content Repurposing Automation.

---

## 📋 Prerequisites

Ensure you have completed the prerequisites listed in the [README](README.md#-prerequisites) before proceeding.

---

## 🔧 Setup Steps

### 1. Import Workflows
1. Clone this repository.
2. In n8n, import `n8n Repurposing Workflow.json` and `Twitter Upload Workflow.json`.
3. Activate both workflows.

### 2. Configure Credentials
In n8n, create credentials for:
- **Airtable:** Personal Access Token with `data.records:write` scope.
- **OpenAI:** API Key.
- **YouTube:** OAuth2 or API Key.
- **RapidAPI:** API Key for `youtube-info-download-api`.
- **Upload-Post:** API Key from dashboard.
- **Slack:** OAuth2 or Incoming Webhook.

### 3. Update Node References
- Replace Airtable Base/Table IDs in all Airtable nodes.
- Update Slack channel IDs in notification nodes.
- Set your Twitter handle in `Code: Extract Post URL` if needed.

### 4. Test the Workflow
1. Add a record to Airtable with a YouTube URL and `Status = Ready`.
2. Wait for the schedule trigger or execute manually.
3. Verify:
   - Workflow A creates a draft with `Status = Needs Review`.
   - Slack notification is received.
   - Change status to `Upload`.
   - Workflow B publishes the tweet and updates `Status = Published`.

---

## 🛡️ Error Handling & Recovery

### Error Recovery Steps
1. Check Airtable `Error Message` and `Failed Node` fields.
2. Review Slack alert for details.
3. Fix the issue (e.g., API quota, invalid URL).
4. Reset `Status` to `Ready` or `Upload` to retry.

### Common Issues
- **Twitter 403 Error:** Disable `X Long Text as Single Post` in Upload-Post node.
- **Invalid YouTube URL:** Ensure URL is valid and accessible.
- **Silent Failures:** Workflow includes `If` nodes to catch silent failures and route to error handler.

---

## 💡 Pro Tips

- **Sanitize Credentials:** Ensure no API keys or tokens are committed to the repository.
- **Demo Video:** Record a Loom video showing the full workflow execution and include it in your portfolio.
- **Highlight Reliability:** Emphasize the error handling strategy in your portfolio description.
- **Document Learnings:** Add a section about challenges faced (e.g., Twitter API limitations) and how you solved them.

---

## 📞 Support

For questions or issues, please open an issue in this repository or contact the author.

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
