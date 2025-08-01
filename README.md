# CREW_AI_PROJECT

An intelligent content creation system using CrewAI that automatically researches and writes blog posts based on YouTube video content. This project leverages AI agents to extract information from YouTube videos and transform it into engaging blog content.

## 🚀 Features

- **Automated Research**: AI agent extracts and analyzes content from YouTube videos
- **Content Generation**: Creates compelling blog posts from video transcriptions
- **Multi-Agent Workflow**: Sequential processing with specialized agents
- **YouTube Integration**: Direct access to YouTube channel content
- **Memory & Caching**: Enhanced performance with persistent memory

## 📁 Project Structure

```
CREW_AI_PROJECT/
├── crew.py          # Main execution file
├── agents.py        # AI agent definitions
├── tasks.py         # Task definitions for agents
├── tools.py         # YouTube integration tools
├── requirements.txt  # Python dependencies
├── .env             # Environment variables (create this)
└── README.md        # This file
```

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CREW_AI_PROJECT
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

## 🤖 AI Agents

### Blog Researcher Agent
- **Role**: YouTube video content researcher
- **Goal**: Extract relevant video transcriptions for specified topics
- **Expertise**: AI, Data Science, Machine Learning, GenAI
- **Features**: Memory enabled, delegation allowed

### Blog Writer Agent
- **Role**: Content creator and storyteller
- **Goal**: Transform video content into engaging blog narratives
- **Expertise**: Simplifying complex topics for accessibility
- **Features**: Memory enabled, focused content creation

## 📋 Tasks

### Research Task
- **Description**: Identifies and extracts detailed information from YouTube videos
- **Output**: Comprehensive 3-paragraph research report
- **Agent**: Blog Researcher

### Writing Task
- **Description**: Creates blog content from researched information
- **Output**: Summarized blog post with enhanced narrative
- **Agent**: Blog Writer
- **Output File**: `new-blog-post.md`

## 🛠️ Tools

### YouTube Channel Search Tool
- **Target Channel**: @krishnaik06
- **Functionality**: Extracts video content and transcriptions
- **Integration**: Seamless access to YouTube API

## 🚀 Usage

1. **Configure your environment**
   ```bash
   # Set your OpenAI API key
   export OPENAI_API_KEY="your_api_key_here"
   ```

2. **Run the main script**
   ```bash
   python crew.py
   ```

3. **Customize topics**
   Edit the topic in `crew.py`:
   ```python
   result = crew.kickoff(inputs={'topic': 'Your Topic Here'})
   ```

## ⚙️ Configuration

### Crew Settings
- **Process**: Sequential execution
- **Memory**: Enabled for context retention
- **Caching**: Enabled for performance
- **Max RPM**: 100 requests per minute
- **Share Crew**: Enabled for collaboration

### Model Configuration
- **Model**: GPT-4o (OpenAI's latest model)
- **Provider**: OpenAI

## 📊 Output

The system generates:
- **Research Report**: Detailed analysis of video content
- **Blog Post**: Engaging narrative in markdown format
- **Console Output**: Real-time execution feedback

## 🔧 Customization

### Adding New Agents
1. Define in `agents.py`
2. Import in `crew.py`
3. Add to crew configuration

### Modifying Tasks
1. Edit task descriptions in `tasks.py`
2. Adjust expected outputs
3. Update agent assignments

### Changing YouTube Channel
1. Modify `youtube_channel_handle` in `tools.py`
2. Update tool configuration

## 🐛 Troubleshooting

### Common Issues

1. **Import Error**: "crewai could not be resolved"
   - Solution: Restart your IDE/editor
   - Ensure correct Python interpreter is selected

2. **API Key Error**
   - Verify `.env` file exists with correct API key
   - Check environment variable loading

3. **Model Access Error**: "The model does not exist or you do not have access to it"
   - Solution: Update to a supported model like "gpt-4o" or "gpt-3.5-turbo"
   - Check your OpenAI API plan and model access

4. **YouTube Tool Issues**
   - Verify channel handle is correct
   - Check internet connectivity

## 📝 Dependencies

- `crewai`: Main AI framework
- `crewai_tools`: YouTube integration tools
- `python-dotenv`: Environment variable management
- `langchain-huggingface`: Language model integration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For issues and questions:
1. Check the troubleshooting section
2. Review CrewAI documentation
3. Open an issue in the repository

---

**Note**: Make sure to replace `your_openai_api_key_here` with your actual OpenAI API key in the `.env` file.