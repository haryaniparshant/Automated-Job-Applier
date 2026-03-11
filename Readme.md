**Project**
Automated Job Applier — a small utility (Jupyter notebook) to send customized job-application emails
to contacts listed in an Excel file. Use responsibly and never for unsolicited spam.

**Purpose**
This notebook automates sending application emails (with an attached resume) to addresses
listed in `Software Houses.xlsx`.

**Stack**
- **Python:** 3.8+
- **Libraries:** pandas, openpyxl

**Prerequisites**
- Place `Software Houses.xlsx` and your resume file (default: `Parshant_Resume.pdf`) in the project root.
- Configure sender credentials securely (see Security note).

**Setup**
1. Create and activate a virtual environment:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1   # PowerShell
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook `Email_Python_script.ipynb` in Jupyter and update the sender credentials or
set environment variables as recommended.

**How to use**
- Edit the sender email and password in the notebook (or set environment variables):

- Run the notebook cells: the notebook reads `Software Houses.xlsx`, constructs personalized
	messages, attaches your resume, and sends emails via Gmail's SMTP server.

**Security & Notes**
- Do NOT hard-code plain-text passwords in the notebook. Use app passwords (for Gmail) and
	environment variables instead.
- This tool sends real emails — test with a small sample first and respect recipient consent.
- The notebook uses `pandas` to read Excel files; ensure `openpyxl` is available for `.xlsx` support.