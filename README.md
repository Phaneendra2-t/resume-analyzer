# 🎯 Professional Resume-Job Match Analyzer

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Phaneendra2-t/resume-analyzer/pulls)

An expert AI-powered career advisor and HR recruiter tool that evaluates how well your resume matches a specific job description. Get actionable insights to optimize your resume for both human recruiters and Applicant Tracking Systems (ATS).

![Resume Analyzer Demo](https://img.shields.io/badge/Status-Active-success)

## 📸 Screenshots

### Web Interface
Modern, intuitive interface with real-time analysis and beautiful gradient design.

### Analysis Results
Comprehensive match scoring with color-coded skills, keywords, and actionable improvements.

## ✨ Features

### 📊 Comprehensive Analysis
- **Match Score**: Overall compatibility percentage (0-100%)
- **Skills Gap Analysis**: Identify matched and missing critical skills
- **Keyword Optimization**: Extract and compare important keywords and phrases
- **ATS Compatibility Check**: Detect formatting issues that could confuse ATS software
- **Language & Tone Assessment**: Evaluate writing quality, action verbs, and metrics usage

### 🚀 Actionable Insights
- 5 specific, prioritized improvement recommendations
- Keyword suggestions with exact phrases to add
- Sample bullet point rewrites for maximum impact
- Professional formatting guidelines

### 💼 Professional Features
- Modern, intuitive web interface
- Real-time analysis
- Downloadable text reports
- Command-line interface option
- Mobile-responsive design

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Phaneendra2-t/resume-analyzer.git
   cd resume-analyzer
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Access the web interface**
   - Open your browser and go to: `http://localhost:5000`
   - The application will be running on your local machine

## 📖 Usage

### Web Interface (Recommended)

1. **Start the server**
   ```bash
   python app.py
   ```

2. **Open your browser** to `http://localhost:5000`

3. **Input your data**
   - Paste your complete resume in the left text area
   - Paste the job description in the right text area

4. **Click "Analyze Match"**
   - Wait for the analysis to complete (usually 2-5 seconds)
   - Review your comprehensive match report

5. **Download the report** (optional)
   - Click "Download Full Report" to save a text version

### Command-Line Interface

For terminal/command prompt usage:

```bash
python resume_analyzer.py
```

Follow the prompts to:
1. Paste your resume text (press Enter twice when done)
2. Paste the job description (press Enter twice when done)
3. View the analysis in your terminal
4. Find the saved report in `resume_analysis_report.txt`

## 📋 What Gets Analyzed

### 1. Match Score (0-100%)
- Overall compatibility between your resume and the job
- Weighted combination of keyword and skills matching
- Clear interpretation (Excellent/Good/Needs Improvement)

### 2. Skills Analysis
- **Matched Skills**: Technical and soft skills you have that match the job
- **Missing Skills**: Critical skills from the job description you should add
- Covers: programming languages, frameworks, tools, methodologies, soft skills

### 3. Keyword Optimization
- **Matched Keywords**: Important terms already in your resume
- **Missing Keywords**: High-priority terms to incorporate
- **Key Phrases**: Multi-word expressions that matter
- Percentage match rate

### 4. ATS Compatibility
- Formatting issues detection (tables, columns, special characters)
- Standard section presence check
- Contact information visibility
- Font and structure recommendations

### 5. Language & Tone
- Action verb usage assessment
- Quantifiable achievements check (metrics, percentages, numbers)
- Passive voice detection
- First-person pronoun usage
- Sentence length optimization

### 6. Top 5 Improvements
- Prioritized, actionable recommendations
- Specific examples and rewrites
- Focus on highest-impact changes
- Skills, keywords, and formatting guidance

## 💡 Tips for Best Results

### Resume Input
- Include ALL sections: Summary, Experience, Education, Skills, Certifications
- Use your actual resume text, not a summary
- Include dates, company names, and job titles
- Keep original formatting as much as possible

### Job Description Input
- Copy the complete job posting
- Include: title, requirements, responsibilities, qualifications
- Don't edit or summarize - paste the full description
- Include both required and preferred qualifications

### Interpreting Results

**Match Score Guide:**
- **80-100%**: Excellent match - apply with confidence
- **60-79%**: Good match - optimize with suggested improvements
- **40-59%**: Moderate match - significant revisions needed
- **0-39%**: Poor match - consider if this role is right for you

### Taking Action

1. **Start with Skills**: Add missing critical skills you actually have
2. **Optimize Keywords**: Naturally incorporate missing keywords
3. **Quantify Achievements**: Add specific metrics and numbers
4. **Strengthen Verbs**: Replace weak verbs with powerful action words
5. **Check ATS**: Ensure simple, clean formatting

## 🎨 Interface Features

### Modern Design
- Clean, professional gradient interface
- Intuitive two-column input layout
- Color-coded results (green for matches, red for gaps)
- Responsive design works on all devices

### Visual Indicators
- 🎯 Match score with interpretation
- ✅ Success indicators
- ❌ Missing elements
- ⚠️ Warnings and suggestions
- 📊 Percentage badges

### User Experience
- Real-time validation
- Loading indicators
- Error handling
- Smooth scrolling to results
- One-click report download

## 🔧 Technical Details

### Architecture
- **Backend**: Python with Flask web framework
- **Frontend**: Modern HTML5, CSS3, JavaScript
- **Analysis Engine**: Custom NLP-based matching algorithms
- **No external APIs**: Runs completely offline

### Key Components

1. **`resume_analyzer.py`**: Core analysis engine
   - Keyword extraction and matching
   - Skills gap analysis
   - ATS compatibility checking
   - Language and tone evaluation

2. **`app.py`**: Flask web server
   - REST API endpoints
   - Request handling
   - Report generation

3. **`templates/index.html`**: Web interface
   - Responsive UI
   - Interactive analysis display
   - Report download functionality

## 📊 Analysis Methodology

### Keyword Matching
- Extracts meaningful terms (3+ characters)
- Filters common stop words
- Identifies technical phrases
- Calculates intersection and gaps

### Skills Detection
- Pattern matching for technical skills
- Framework and tool recognition
- Soft skills identification
- Industry-specific terminology

### ATS Scoring
- Format compatibility checks
- Standard section detection
- Contact information validation
- Special character warnings

### Language Quality
- Action verb dictionary (25+ powerful verbs)
- Quantifiable achievement detection
- Passive voice pattern matching
- Pronoun usage analysis

## 🚀 Advanced Usage

### Batch Processing
For multiple resumes or job descriptions, you can modify the code to:
- Process multiple files
- Generate comparison reports
- Track improvements over time

### Customization
Edit `resume_analyzer.py` to:
- Add industry-specific keywords
- Adjust scoring weights
- Include additional analysis criteria
- Customize report formatting

### Integration
The analyzer can be integrated into:
- Career counseling platforms
- HR recruitment systems
- Job application portals
- Resume building tools

## 🔒 Privacy & Security

- **100% Local**: All processing happens on your machine
- **No Data Storage**: Nothing is saved or transmitted
- **No Internet Required**: Works completely offline
- **No Tracking**: Your data never leaves your computer

## 🆘 Troubleshooting

### Port Already in Use
If port 5000 is busy:
```python
# Edit app.py, change the last line to:
app.run(debug=True, host='0.0.0.0', port=5001)
```

### Module Not Found
```bash
pip install --upgrade -r requirements.txt
```

### Analysis Takes Too Long
- Reduce resume/job description length
- Check for very large text blocks
- Ensure Python 3.8+ is installed

### Results Not Showing
- Check browser console for errors (F12)
- Ensure both text areas have content
- Try refreshing the page

## 📈 Future Enhancements

Potential features for future versions:
- PDF resume upload and parsing
- Multiple job description comparison
- Industry-specific optimization
- Resume template suggestions
- LinkedIn profile integration
- Cover letter analysis
- Interview question preparation

## 📝 Example Use Case

**Scenario**: Software Engineer applying to a Senior Backend Developer role

1. **Input**: 
   - Resume with 5 years experience in Python/Django
   - Job description requiring Python, AWS, microservices

2. **Analysis Results**:
   - Match Score: 72%
   - Missing Skills: AWS, Kubernetes, GraphQL
   - Keyword Gaps: "microservices", "cloud architecture"
   - Suggestions: Add AWS projects, quantify scalability achievements

3. **Action Taken**:
   - Added AWS certification to Skills
   - Rewrote bullet: "Built microservices architecture serving 1M+ requests/day"
   - Incorporated "cloud-native" and "distributed systems" keywords

4. **New Score**: 89% ✅

## 🤝 Contributing

Contributions are welcome! This is a professional tool designed for career optimization.

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Suggestions for Improvements
- Additional analysis criteria
- Industry-specific keyword databases
- Enhanced ATS detection algorithms
- UI/UX improvements
- PDF resume parsing
- Multi-language support

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⭐ Star History

If you find this tool helpful, please consider giving it a star! ⭐

## 🙏 Acknowledgments

- Built with Flask and Python
- Inspired by the need for better resume optimization tools
- Designed to help job seekers worldwide

## 🎓 Best Practices

### Resume Writing Tips
1. **Quantify Everything**: Use numbers, percentages, dollar amounts
2. **Action Verbs**: Start bullets with strong verbs (achieved, led, developed)
3. **Relevance**: Tailor each resume to the specific job
4. **Clarity**: Use clear, concise language
5. **Format**: Keep it simple and ATS-friendly

### Job Application Strategy
1. **Research**: Understand the company and role
2. **Customize**: Never use a generic resume
3. **Keywords**: Mirror the job description language
4. **Proof**: Have others review your resume
5. **Follow-up**: Track your applications

## 📞 Support

For issues or questions:
1. Check the Troubleshooting section
2. Review the example use cases
3. Ensure all dependencies are installed
4. Verify Python version (3.8+)

---

**Made with ❤️ for job seekers worldwide**

*Optimize your resume. Land your dream job.* 🚀
