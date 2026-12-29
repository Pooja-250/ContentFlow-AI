# ContentFlow AI: Content Management & Delivery MVP

A portfolio demonstration inspired by enterprise content delivery workflows.

## Features
- Dashboard metrics for total, published, pending and draft content
- Upload PDF, DOC/DOCX, TXT, PPT/PPTX and image files
- Edit title, category, tags and text content
- Rule-based quality checks and extractive summary
- Draft → Review → Approved → Published workflow
- Bulk category and tag updates
- Search and filter content library
- SQLite persistence
- Optional Gemini summary, suggestions and tags (set `GEMINI_API_KEY`; model can be changed with `GEMINI_MODEL`)

## Important implementation note
The automatic quality check is **rule-based**. The separate Gemini review uses an LLM, sends the text to Google and needs human review. Text is extracted from TXT, PDF, DOCX and PPTX files. For DOC, PPT, images or scanned PDFs, paste the text on the edit screen. Publishing only changes a status in this app. It does not connect to Adobe CMS, Workfront or SharePoint. There is no login. Human review is required.

## Run on Windows
1. Install Python 3.10 or newer.
2. Extract the ZIP and open the folder in VS Code.
3. In the terminal run:

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

4. Open http://127.0.0.1:5000

## Run on macOS/Linux
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Manual QA checks
1. Upload a TXT file and confirm it appears as Draft.
2. Edit title, category, tags and text; save and verify.
3. Click Check and review the issues and summary.
4. Move an item to Review, Approved, then Published.
5. Select several rows and apply a bulk category or tags.
6. Search by title or category.
7. Delete an item and confirm it disappears.


## Screenshots

### Dashboard
![Dashboard](dashboard.png)<img width="827" height="424" alt="Dashboard (3)" src="https://github.com/user-attachments/assets/8f4cb64c-823f-4e24-ae45-c55a4ab10a4d" />
 


### Quality check
![Quality check](check.png) <img width="692" height="380" alt="check" src="https://github.com/user-attachments/assets/2ad622cd-d15f-4c73-8a5e-c9134f8ca742" />


### Gemini AI review
![Gemini AI review](ai.png)<img width="749" height="395" alt="ai" src="https://github.com/user-attachments/assets/f3778407-f84c-426c-939e-ab3db48614c0" />


## Project structure
```
ContentFlow-AI/
├── app.py
├── requirements.txt
├── README.md
├── templates/   (base, index, edit, analysis)
├── static/style.css
└── uploads/     (uploaded files)
```
