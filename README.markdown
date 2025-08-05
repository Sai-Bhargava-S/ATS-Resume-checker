# ATS Resume Checker

## Overview
The ATS Resume Checker is a web application built with Streamlit that evaluates resumes against job descriptions using Google's Gemini AI model. It helps candidates understand how well their resume aligns with a job's requirements by providing a professional evaluation and a percentage match, including missing keywords and final thoughts.

## Features
- **Resume Upload**: Upload a resume in PDF format.
- **Job Description Input**: Enter the job description to compare against the resume.
- **Resume Analysis**: Get a detailed evaluation of the resume's alignment with the job description, highlighting strengths and weaknesses.
- **Percentage Match**: Receive a percentage score indicating how well the resume matches the job description, along with missing keywords and final thoughts.

## Tech Stack
- **Python**: Core programming language.
- **Streamlit**: For building the web interface.
- **Google Gemini AI**: For analyzing resumes and job descriptions.
- **pdf2image**: To convert PDF resumes to images for processing.
- **PIL (Python Imaging Library)**: For image handling.
- **base64**: For encoding images to be processed by the Gemini model.

## Prerequisites
- Python 3.8 or higher
- A Google Cloud account with access to the Gemini API
- Required Python packages (listed in `requirements.txt`)

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ats-resume-checker.git
   cd ats-resume-checker
   ```
2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up your environment variables:
   - Create a `.env` file in the project root.
   - Add your Google API key:
     ```plaintext
     GOOGLE_API_KEY=your-google-api-key
     ```
5. Install Poppler for `pdf2image`:
   - On Windows: Download and install Poppler from [here](https://github.com/oschwartz10612/poppler-windows) and add it to your system PATH.
   - On Linux/Mac: Install Poppler using your package manager (e.g., `sudo apt-get install poppler-utils` for Ubuntu).

## Usage
1. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```
2. Open the provided local URL (e.g., `http://localhost:8501`) in your browser.
3. Enter a job description in the text area.
4. Upload a resume in PDF format.
5. Click "Tell Me About the Resume" for a detailed evaluation or "Percentage match" for a match score with missing keywords and insights.

## File Structure
- `app.py`: Main application file containing the Streamlit app logic.
- `requirements.txt`: Lists the required Python packages.
- `flow.txt`: (Placeholder for future workflow documentation or additional notes).

## Environment Variables
- `GOOGLE_API_KEY`: Your Google Cloud API key for accessing the Gemini model.

## Limitations
- Only supports PDF resumes.
- Requires a valid Google API key for Gemini AI functionality.
- The first page of the resume is analyzed (additional pages are not processed).

## Future Improvements
- Support for multi-page resume analysis.
- Additional analysis features, such as skill improvement suggestions.
- Enhanced error handling and user feedback.

## Contributing
Contributions are welcome! Please fork the repository and submit a pull request with your changes.

## License
This project is licensed under the MIT License.