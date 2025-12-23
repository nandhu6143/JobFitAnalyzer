# Job Fit Analyzer

## Project Overview

**Job Fit Analyzer** is a Streamlit application designed to help job seekers improve their resumes by evaluating them against job descriptions. The application uses Google Generative AI to analyze resumes, provide detailed evaluations, suggest improvements, and generate overviews. It also features different pages showcasing skills with video tutorials, roadmap images for various tech fields, and tips for crafting effective resumes.

### Features

- **Resume Evaluation**: Analyzes the resume against a given job description and provides a match percentage, missing keywords, and a profile summary.
- **Improvement Suggestions**: Offers actionable feedback to enhance the resume to better align with the job description.
- **Resume Overview**: Generates a brief summary of the resume.
- **Skills and Learning Videos**: Displays skills with YouTube video tutorials.
- **Roadmaps for Learning**: Shows roadmap images for different tech fields.
- **Tips and Tricks for Creating Resumes**: Provides actionable tips for crafting a standout resume.

## UI

![image](https://github.com/user-attachments/assets/f2d01bd9-a3fb-4463-9114-42970d171cf3)
![image](https://github.com/user-attachments/assets/e5879ae1-e367-4f43-8ae2-05d4e08a0335)
![image](https://github.com/user-attachments/assets/94130661-8db4-495d-a98a-737b1f25ce80)
![image](https://github.com/user-attachments/assets/3285a322-7fe1-4200-bdcc-fcb08a7b4e95)

## Setup and Installation

### Prerequisites

- **Python 3.10** or higher
- **Google Gemini API Key**: Get it from [Google AI Studio](https://aistudio.google.com/app/apikey).

### Installation Steps

1. **Clone the Repository:**

   ```bash
   git clone https://github.com/hariprasad-575/JobFitAnalyzer.git
   cd JobFitAnalyzer
   ```

2. **Create a Virtual Environment (Recommended):**

   It is good practice to run the project in a virtual environment.

   ```bash
   # Create the virtual environment
   python -m venv venv

   # Activate the virtual environment
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up Environment Variables:**

   Create a `.env` file in the project root directory and add your Google API Key:

   ```bash
   GOOGLE_API_KEY="your_google_api_key_here"
   ```

5. **Run the Application:**

   ```bash
   streamlit run Home.py
   ```
