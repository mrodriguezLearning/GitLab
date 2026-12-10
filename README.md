# Red Team – DevOps Team Git Practice (`GitLab`)

## Project Overview
This repository is for the **Red Team** DevOps class project (`GitLab`). The goal of this exercise is to simulate a real-world collaborative Git workflow in a team environment. Through this project, team members practice branching, pull requests, code reviews, merging, handling hotfixes, and resolving merge conflicts.

## Collaborators
* **Marco Rodriguez (Release Manager)**
* **Jeff Victorino (Developer 1)**
* **Miles Shinsato**
* **Jordan Wrobel**
* **Sue Sampson (Instructor)**

*(Roles include the Release Manager, Developer 1, Developer 2, Developer 3, and Course Instructor.)*

## Repository Structure
* `index.html` – Base HTML page featuring a title and a favorite quote with author attribution.
* `style.css` – Basic styling for the page layout and quote formatting.
* `README.md` – Project documentation and workflow guidelines.

## Getting Started
1. Accept the repository collaborator invitation on GitHub.
2. Clone the repository to your local machine:
   ```bash
   git clone <repository-url>
   ```
3. Navigate into the project directory:
   ```bash
   cd GitLab
   ```

## Workflow & Branching Strategy
All changes are developed on dedicated feature or hotfix branches and merged into `main` via Pull Requests reviewed by the Release Manager:

1. **`foundation`** – Initial `index.html` setup (Developer 1).
2. **`quotes`** – Adds page heading, blockquote, and empty `style.css` (Developer 2).
3. **`styles`** – Adds CSS styling and links `style.css` to `index.html` (Developer 3).
4. **`hotfix1`** – Corrects the quote author attribution (Developer 1).
5. **`authorupdate`** – Updates the author's name to uppercase and resolves merge conflicts with `main` (Developer 2).
6. **`hotfix2`** – Final pull request review exercise demonstrating PR rejection/closure without merging (Developer 3 & Release Manager).

## Commit Message Convention
To keep the commit history clear and traceable, all commits should follow this format:
```text
<last name>: <brief description of changes>
```
**Example:** `Rodriguez: initial index.html file`

## Reference
* ./TeamGitPractice_2024.pdf