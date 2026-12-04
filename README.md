Project Overview
DeveloperPortfolio is a beginner-level developer portfolio and
computer fundamentals capstone project. It brings together practical
work completed using Linux command-line concepts, Bash scripting, REST
APIs, JSON processing, Git/GitHub, and basic web development.

The project demonstrates how command-line tools can be used to inspect a
computer system, automate routine tasks, collect information from online
APIs, organize technical documentation, and publish a simple portfolio
website. It also includes a personal learning roadmap and a technical
résumé.

The main aim of this project is to apply computer fundamentals in
practical tasks and maintain the work in one organized GitHub
repository.
Project Objectives
- Practise Linux and command-line navigation and system inspection.
- Understand basic hardware information and binary number
  representation.
- Create Bash scripts to generate system reports and compressed
  backups.
- Fetch information from REST APIs using curl.
- Process JSON data using jq and Python.
- Use Git and GitHub to track and manage project files.
- Create and publish a responsive static portfolio website.
- Document a semester-wise learning roadmap and career direction.
Technologies and Tools Used
- Operating system / terminal: Linux command-line concepts and Git
  Bash on Windows
- Shell scripting: Bash
- API requests: curl
- JSON processing: jq and Python
- Version control: Git and GitHub
- Web: HTML and CSS
- Documentation: Markdown
Main Features
1. System profile: Documents workstation hardware and
   operating-system information, along with manual binary conversions.
2. System information script: ShellScripts/sysinfo.sh collects
   system details such as CPU, memory, and top processes and writes a
   report.
3. Backup script: ShellScripts/backup.sh checks the supplied
   folder, creates a timestamped compressed .tar.gz archive, and
   records backup information in a log.
4. REST API practice: Uses curl to retrieve a GitHub profile and
   sample JSONPlaceholder posts. The responses are saved as JSON files.
5. JSON analysis: Uses jq and Python to extract selected fields
   and inspect the returned data.
6. Portfolio website: Includes a static index.html portfolio
   intended for GitHub Pages.
7. Learning roadmap and résumé: Includes a semester-wise learning
   plan and a one-page technical résumé PDF.
Repository Structure
DeveloperPortfolio/
├── Linux/
│   ├── system_profile.md
│   └── commands_output.txt
├── ShellScripts/
│   ├── sysinfo.sh
│   ├── sysinfo_output.txt
│   └── backup.sh
├── API/
│   ├── github_profile.json
│   ├── sample_posts.json
│   └── api_summary.md
├── Portfolio/
│   ├── resume.pdf
│   └── learning_roadmap.md
├── Screenshots/
│   ├── backup_demo.png
│   ├── github_profile.png
│   └── linkedin_profile.png
├── index.html
└── README.md
How to Run the Shell Scripts
Open Git Bash or a compatible Bash terminal in the repository folder.
1. Generate a system information report
chmod +x ShellScripts/sysinfo.sh
./ShellScripts/sysinfo.sh > ShellScripts/sysinfo_output.txt
View the generated report:
cat ShellScripts/sysinfo_output.txt
2. Create a folder backup
Pass the path of an existing folder as an argument:
chmod +x ShellScripts/backup.sh
./ShellScripts/backup.sh ./Portfolio
The script creates a timestamped compressed archive in the backup
directory configured inside the script. It also reports the archive size
and writes a log entry.
API Demonstration
The API folder contains saved JSON responses from:
- GitHub user API for the profile lakshaysaini182-crypto
- JSONPlaceholder posts API for sample post data
Example commands:
curl -s https://api.github.com/users/lakshaysaini182-crypto > API/github_profile.json
curl -s https://jsonplaceholder.typicode.com/posts > API/sample_posts.json
The saved JSON can be inspected with jq, for example:
cat API/github_profile.json | jq '{name: .name, repos: .public_repos, followers: .followers}'
An internet connection is required to fetch fresh API responses. API
output can change over time.
Learning Roadmap
The project documentation includes a semester-wise plan. The current
learning stage focuses on Linux command-line skills, Bash scripting,
Git/GitHub, REST API requests, JSON parsing, and Markdown/HTML
documentation. The next stage plans to cover data structures and
algorithms, databases and SQL, and web development fundamentals. The
longer-term specialization direction documented in the roadmap is Data
Science, including Python data analysis, statistics, SQL, data
pipelines, and introductory machine learning.
Project Outcome
This capstone combines several computer fundamentals topics in one
practical repository. It provides evidence of command-line practice,
basic automation, API data retrieval and processing, version-control
use, technical documentation, and a portfolio website. It also creates a
foundation for learning more advanced software and data skills.
Author
- Name: Lakshay
- Roll Number: 26017 22005
- Programme: B.Sc. Computer Science
- Section: A
- University: K.R. Mangalam University
Links
- GitHub Profile: https://github.com/lakshaysaini182-crypto
- Project Repository:
  https://github.com/lakshaysaini182-crypto/DeveloperPortfolio
- LinkedIn: https://linkedin.com/in/lakshay-saini-961110431/
- Email: lakshaysaini182@gmail.com
