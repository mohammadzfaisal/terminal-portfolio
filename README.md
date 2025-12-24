# CloudOS Terminal Portfolio

**CloudOS** is an interactive, Linux-style developer portfolio built with [Hugo](https://gohugo.io/). It emulates a terminal environment to showcase professional experience, cloud engineering skills, and projects in a unique, command-line interface.

## 📖 User Manual

### 1. Introduction
Welcome to the interactive terminal portfolio of **Mohammad Faisal**. This website emulates a Linux-based environment. 

Upon loading, you will see a simulated **Boot Sequence** initializing "Cloud Resources," "VPC Networks," and "Kubernetes Pods". Once the boot is complete, you will be dropped into the command shell.

### 2. Interface Basics
* **The Prompt:** You will see `[user@myterminal]:~$`. This is where you type commands.
* **Auto-Completion:** Start typing a command and press the `TAB` key to autocomplete.
* **History:** Use the `Up` and `Down` arrow keys to cycle through previously typed commands.
* **CRT Effect:** The screen features a retro "glow" and scanline effect.

### 3. Command Reference

#### 📂 Profile & Bio
| Command | Description |
| :--- | :--- |
| `whois` | Displays the "About Me" card (Name, Profession, Location, Bio). |
| `social` | Lists social media links (GitHub, LinkedIn). |
| `skills` | Displays technical skills with visual progress bars. |
| `work` | Displays a timeline of professional work experience. |
| `education` | Shows academic background and degrees. |
| `certifications`| Lists earned certifications (e.g., AWS, CKA). |

#### ☁️ Cloud Modules (Simulation)
These commands simulate live cloud environment checks, showcasing the engineer's specialization.
| Command | Description |
| :--- | :--- |
| `k8s` | Checks the status of the Kubernetes cluster (Nodes, Health, CPU/Memory). |
| `terraform` | Runs a simulated `terraform plan` to view infrastructure changes. |
| `uptime` | Shows how long the "system" (career) has been running since start. |

#### 📄 Content & Files
| Command | Description |
| :--- | :--- |
| `projects` | Lists technical projects with descriptions and links. |
| `posts` | Displays a list of engineering blog posts. |
| `ls` | Lists the basic files in the current directory. |
| `ls -al` | **Advanced Listing.** Simulates reading system files and **triggers a Resume PDF download prompt**. |

#### 🛠️ System Utilities
| Command | Description |
| :--- | :--- |
| `help` | Displays the main help menu. |
| `clear` | Wipes the terminal screen clean. |
| `exit` | Terminates the session (simulates closing the window). |
| `version` | Displays the current system version (2.1.0). |

### 4. Advanced Interaction

**File Operations**
* **`cat <filename>`**: Reads the content of a file (e.g., `cat projects.md` or `cat [post-slug]`).
* **`curl <target>`**: Fetches external data or files.
    * `curl resume`: Downloads the PDF resume.
    * `curl github`: Redirects to GitHub.
    * `curl linkedin`: Redirects to LinkedIn.

**Graphical Mode**
* **`startx`**: Simulates starting a window manager and redirects the user to the standard GUI website (configured as `https://ysap.sh/`).

### 5. Easter Eggs 
* **Sudo:** Tying `sudo` will result in a "permission denied" error.
* **Source:** Typing `source` displays the GitHub repo ASCII art.
* **Fork Bomb:** The classic `:(){:|:&};:` command is safely neutralized.
