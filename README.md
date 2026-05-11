# GenCraft
An Ai tool to generate images,code and text

Project link:https://gencraft.lovable.app/

Prompt library
1.MASTER APP PROMPT
Create a modern AI Content Generator web application.
The application must allow users to generate:
* Text content, Images, Code snippets
The UI should be modern, responsive, minimal, and professional.
Main Features:
- Sidebar navigation,
- Dark/light mode toggle
- User authentication
- Prompt input box
- Generate button
- Copy/download results
- History section
- Mobile responsive layout
- Smooth animations
Tabs:
- Text Generator, Image Generator- Code Generator


Use modern UI/UX like ChatGPT and Notion.
Technology stack:
- React
- Tailwind CSS
- Node.js backend
- OpenAI API integration
Add loading animations and error handling.
The homepage should include:
- Hero section
- Pricing cards
- Features section
- Testimonials
- Footer

Color palette:
- Black, white, purple accents
Make the design clean and futuristic.

2.TEXT GENERATOR PROMPTS
Create a text generation page.
Features:
- Blog topic input
- Tone selector
- Word count selector
- SEO optimization
- Generate title and article
-Copy text button
- Prompt text area
- Generate button
- Copy text button
- Regenerate button
- Export to PDF
Output should be well formatted with headings and paragraphs.

3.IMAGE GENERATOR PROMPTS
Create an AI image generation page.
Features:
- Prompt input
- Style presets
- Generate image button
- Image preview
- Download image button
- Image history gallery
Styles:
- Realistic
- Anime
- Cyberpunk
- 3D Render
- Minimalist
Display generated images in a modern gallery layout.

4.CODE GENERATOR PROMPTS
Create an AI code generator page.
Features:
- Prompt input
- Programming language selector
- Generate code button
- Syntax highlighting
- Copy code button
- Download code button
- Code explanation feature
- Bug fixing feature
- Code optimization suggestions
- Dark/light mode
- Responsive layout
Supported programming languages:
- Python, JavaScript, TypeScript, HTML, CSS, React, Next.js, Node.js, Java, C++, C,C#, PHP, Ruby, Go, Rust, Swift, Kotlin, Dart, SQL, Bash, PowerShell, XML, JSON
Framework support:
- Tailwind CSS, Express.js, Django, Flask, FastAPI, Spring Boot, Laravel, Ruby on Rails, ASP.NET, Vue.js, Angular, Svelte
Display generated code in a professional code editor style like VS Code.
Include line numbers and syntax highlighting.
Include a code editor interface.

5.SIMPLE DATABASE PROMPT
Create database models for:
- Users
- Generated text
- Generated images
- Generated code
- Prompt history

6.SIMPLE AUTH PROMPT
Add authentication:
- Email/password login
- Google login
- User dashboard

7.SIMPLE UI PROMPT
Design a modern AI SaaS interface.
Requirements:
- Dark mode, Rounded cards, Smooth animations, Minimal design, Responsive layout, Sidebar navigation
The interface should feel clean and futuristic.

8.SIMPLE MVP PROMPT 
Build a simple AI content generator MVP. simplest working version

Features:
- Text generation
- Image generation
- Code generation
- Prompt input
- Generate button
- Copy/download functionality
- Responsive modern UI

Use React, Tailwind CSS, and OpenAI API.
Keep it simple, clean, and fast.







Prompt Engineering Case Study 
(Text + Images + Code)
1. Problem Statement
Users want one platform that can:
•	generate written content 
•	generate images 
•	generate programming code 
Most tools only focus on one type of generation.
The goal is to build a single AI-powered platform that combines all three.

2. Objective
Develop an AI application capable of:
•	text generation 
•	image generation 
•	code generation 
Using:
•	AI APIs 
•	prompt engineering 
•	modern UI/UX

3. Core Features
Feature	Description
Text Generator	Create blogs, captions, emails, articles
Image Generator	Generates AI images from prompts
Code Generator	Produces code in multiple languages
Prompt Optimization	Improves user prompts automatically
Download/Copy	Export generated results
Responsive UI	Works on desktop and mobile

4. Prompt Engineering Strategy
Prompt engineering is the process of designing prompts that produce:
•	accurate outputs 
•	structured responses 
•	consistent quality
5. Prompt Structures Used
A. Text Generation Prompt
You are an expert AI writer.
Generate high-quality content based on the user's request.
Requirements:
- Clear structure
- Engaging tone
- SEO optimized
- Proper grammar
- Human-like writing

User Prompt:
{user_input}
Purpose
Improvements:
•	readability 
•	structure 
•	professionalism 
B. Image Generation Prompt
Create a high-quality AI-generated image.
Style:
{style}
Requirements:
- detailed
- cinematic lighting
- high resolution
- realistic composition
Prompt:
{user_input}
Purpose
Products:
•	cleaner visuals 
•	consistent styles 
•	better detail quality
C. Code Generation Prompt
You are a senior software engineer.

Generate clean, optimized, production-ready code.

Requirements:
- include comments
- follow best practices
- avoid bugs
- use modern syntax
Programming Language:
{language}
Task:
{user_input}
Purpose
Improvements:
•	code quality 
•	maintainability 
•	readability 
6. Prompt Engineering Techniques
Few Shot Prompting
Providing examples before generation.
Example:
Example Input:
Create a Python login form.
Example Output:
[example code]
Now generate:
{user_prompt}
Benefit
•	improves consistency 
•	reduces hallucinations 
________________________________________
Role Prompting
Giving the AI a professional role.
Example:
•	“You are a senior developer” 
•	“You are an expert designer” 
•	“You are a professional copywriter” 
Benefit
Improves output quality.
Constraint Prompting
Adding rules and limits.
Example:
Requirements:
- maximum 300 words
- beginner friendly
- use bullet points
Benefit
Controls output structure.
7. System Architecture
Frontend
•	React 
•	Tailwind CSS 
Backend
•	Node.js 
•	Express.js 
AI Layer
•	OpenAI API 
Database
•	PostgreSQL 
Hosting
•	Vercel
8. Challenges Faced
Challenge	Solution
Inconsistent AI outputs	Better prompt engineering
Poor image quality	More descriptive prompts
Hallucinated code	Constraint-based prompting
Long response times	Optimized API requests
Generic text outputs	Role prompting
10. Key Learnings
•	Better prompts = better AI outputs 
•	Specific prompts outperform vague prompts 
•	Role-based prompting improving professionalism 
•	Structured prompts improve consistency 
•	Multi-modal AI apps require separate prompt systems
11. Future Improvements
Potential upgrades:
•	voice generation 
•	video generation 
•	AI agents 
•	workflow automation 
•	team collaboration 
•	multilingual support


12. Conclusion
This case study demonstrates how prompt engineering improves the performance of a multi-modal AI content generator.
By combining:
•	structured prompts 
•	role prompting 
•	constraints 
•	optimized AI workflows 
the platform can generate:
•	high-quality text 
•	professional code 
•	visually appealing images 
with improved consistency and user experience.


