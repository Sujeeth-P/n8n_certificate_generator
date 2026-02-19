#  Certificate Generation Automation (n8n)

This project automates certificate generation using **Google Sheets, Google Slides, and Google Drive** inside n8n.

It reads participant names from a Google Sheet, replaces placeholders in a Google Slides certificate template, exports the slide as a PDF, and uploads the final certificate to a specific Google Drive folder.

---

## 🚀 Workflow Overview

The automation follows this sequence:

1. **Manual Trigger**
   Workflow starts when clicking **“Execute Workflow”** in n8n.

2. **Fetch Participants (Google Sheets)**

   * Reads rows from a spreadsheet.
   * Extracts the `name` field for certificate personalization.

3. **Loop Through Each Participant**

   * Uses **Split in Batches** to process one participant at a time.

4. **Replace Placeholder in Google Slides**

   * Replaces `<name>` with actual participant name.
   * Uses a predefined Google Slides template.

5. **Export Certificate as PDF**

   * Downloads the updated presentation as a PDF file.

6. **Upload to Google Drive**

   * Saves the generated certificate in the `Certificate_gene` folder.
   * File name is dynamically set to participant name.

7. **Wait Node**

   * Prevents API throttling.
   * Loops back to process next participant.

---

## 🏗 Architecture

```
Google Sheets → Loop → Google Slides (Replace Text)
→ Export PDF → Upload to Drive → Wait → Next Item
```

---

## 📂 Required Resources

### 1️⃣ Google Sheet

* Must contain a column:

  * `name` → Used for certificate generation

### 2️⃣ Google Slides Template

* Must contain placeholder text:

  ```
  <name>
  ```
* The workflow replaces this dynamically.

### 3️⃣ Google Drive Folder

* Destination folder where certificates are uploaded.

---

## 🔑 Required Credentials (n8n)

You must configure:

* Google Sheets OAuth2
* Google Slides OAuth2
* Google Drive OAuth2

Ensure proper permissions:

* Sheets: Read access
* Slides: Edit access
* Drive: Upload access

---

## ⚙️ Configuration Details

| Component                    | Purpose                   |
| ---------------------------- | ------------------------- |
| Manual Trigger               | Starts workflow           |
| Google Sheets                | Reads participant list    |
| Split in Batches             | Loops through each row    |
| Google Slides (Replace Text) | Inserts participant name  |
| Google Drive (Download)      | Converts slide to PDF     |
| Google Drive (Upload)        | Stores final certificate  |
| Wait                         | Controls execution timing |

---

## 🧠 Important Notes

* The placeholder text **must exactly match** `<name>`
* The sheet column key must be `name`
* Make sure the Slide object ID is valid
* Workflow is currently set to **inactive**

---

## 📦 How to Use

1. Import the JSON workflow into n8n.
2. Configure Google credentials.
3. Verify:

   * Spreadsheet ID
   * Slides template ID
   * Drive folder ID
4. Click **Execute Workflow**
5. Certificates will be generated and uploaded automatically.

---

## 🔄 Future Improvements (Optional)

* Auto-trigger on new sheet entry
* Send certificate via Gmail
* Add certificate ID generation
* Add error logging
* Add email verification before generation

---

Any Doubts?

If you have questions, need help with setup, or want to extend this workflow:

Contact:
📧 Email: sujeeth9487@gmail.com

💼 LinkedIn: https://www.linkedin.com/in/sujeeth-p-00385b366

