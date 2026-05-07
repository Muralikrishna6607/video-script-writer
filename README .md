**Video Script Writer**

An AI-powered Streamlit application that generates professional video
scripts for multiple content platforms using the Groq API and Llama 3.1
models.

**Live Project**

GitHub Repository:

[Video Script Writer
Repository](https://github.com/Muralikrishna6607/video-script-writer.git?utm_source=chatgpt.com)

**Features**

**1. Multi-Platform Script Generation**

Generate scripts optimized for:

-   YouTube Videos

-   Instagram Reels / YouTube Shorts

-   LinkedIn Videos

-   Podcasts

**2. Multiple Output Styles**

Choose your preferred script format:

**Full Script**

Complete word-for-word script with flow and transitions.

**Storyboard**

Scene-by-scene structure including:

-   Visuals

-   Voiceovers

-   Text on Screen

**Podcast Outline**

Audio-focused structure with:

-   Host/GUEST sections

-   Segment breakdowns

-   CTA and Outro

**Summary**

Detailed topic explanation in paragraph format.

**3. Customizable Tone & Audience**

**Available Tones/Vibes**

-   Casual

-   Professional

-   Funny

-   Creative

-   Informative

**Viewer Types**

-   General Audience

-   Students

-   Beginners

-   Experts

-   Kids

**4. Multi-Language Support**

Generate scripts in:

-   English

-   Hindi

-   Telugu

-   Spanish

-   French

-   German

**5. Adjustable Video Duration**

Set custom duration in seconds and generate scripts accordingly.

**6. Previous Script History**

-   Automatically stores generated scripts

-   View previous scripts inside the sidebar

-   Persistent history using JSON storage

**7. Download Scripts**

Download generated scripts as .txt files instantly.

**8. Streamlit-Powered UI**

-   Clean UI

-   Interactive controls

-   Fast script generation

-   Real-time output rendering

**Tech Stack**

-   Python

-   Streamlit

-   Groq API

-   Llama 3.1 Model

-   Python Dotenv

**Installation Guide**

**1. Clone the Repository**

git clone https://github.com/Muralikrishna6607/video-script-writer.git\
\
cd video-script-writer

**2. Create Virtual Environment**

**Windows**

py -m venv .venv\
\
.\\.venv\\Scripts\\activate

**macOS / Linux**

python3 -m venv venv\
\
source venv/bin/activate

**3. Install Dependencies**

pip install -r requirements.txt

**4. Setup Environment Variables**

Create a .env file in the project root directory.

Example:

GROQ_API_KEY=\"your_groq_api_key\"

**5. Run the Application**

streamlit run app.py

**Project Structure**

video-script-writer/\
│\
├── app.py\
├── requirements.txt\
├── .env\
├── history.json\
├── README.md\
└── .gitignore

**Requirements**

Example requirements.txt

streamlit==1.45.1\
python-dotenv==1.1.0\
groq==0.24.0

**Environment Variables**

  -----------------------------------------------------------------------
  **Variable**              **Description**
  ------------------------- ---------------------------------------------
  GROQ_API_KEY              API key for Groq LLM access

  -----------------------------------------------------------------------

**Example Use Cases**

-   Educational video scripts

-   Podcast planning

-   Social media reels

-   LinkedIn professional content

-   Storyboarding

-   Multilingual content creation

**Application Features Preview**

-   Script Generation

-   Previous Script History

-   Download Script Option

-   Multi-language Output

-   Duration-Based Content

**Future Improvements**

-   Voice generation

-   AI thumbnail generation

-   Export to PDF/DOCX

-   User authentication

-   Database storage

-   Cloud deployment

-   Multiple AI model support
