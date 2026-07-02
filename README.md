# English Through Kannada Learning App

This project is a simple learning application built with **Next.js** to help Kannada-speaking learners understand basic English grammar in an easy and structured way. It includes lesson pages, bilingual explanations, examples, quiz-based progression, and lesson unlocking.

The goal of this project is to make English learning feel simple, guided, and beginner-friendly.

---

## About This Project

This application is designed as a prototype for learning English through Kannada. It currently includes:

- Lesson-based learning flow
- Kannada and English explanations
- Grammar examples
- Quiz system
- Lesson unlock progression
- Basic progress tracking
- Offline-ready UI concept

---

## Before You Start

Before running this project on your computer, make sure you install these tools first:

### Required Software

- **Visual Studio Code**  
  Official download: [https://code.visualstudio.com/download](https://code.visualstudio.com/download) [web:364]

- **Git**  
  Official download: [https://git-scm.com/install/](https://git-scm.com/install/) [web:353]

- **Node.js**  
  Official download: [https://nodejs.org/en/download](https://nodejs.org/en/download) [web:362]

### Important Note

- Git should be installed before using the clone method. [web:353]
- Node.js installation includes **npm** (Node Package Manager), which is required to install project dependencies and run the app. [web:362]
- VS Code can be installed either using the standard installer or ZIP-based setup on Windows. [web:361]

---

## Method 1: Clone the Repository Using Git

This is the recommended method.

### Step 1: Copy the Repository Link

Go to the GitHub repository of this project and copy the repository URL.

It usually looks like this:

```bash
https://github.com/your-username/your-repository-name.git
```

### Step 2: Open Terminal

Open any one of the following on your computer:

- Command Prompt
- PowerShell
- Git Bash
- VS Code Terminal

### Step 3: Move to the Folder Where You Want the Project

Example:

```bash
cd Desktop
```

Or:

```bash
cd Documents
```

### Step 4: Clone the Repository

Paste your repository link into this command:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

Then press Enter.

### Step 5: Open the Project Folder

After cloning is complete:

```bash
cd your-repository-name
```

### Step 6: Open the Project in VS Code

You can open it using:

```bash
code .
```

If `code .` does not work, open VS Code manually and use:

- **File > Open Folder**
- Select the cloned project folder

---

## Method 2: Download ZIP and Open in VS Code

This method is useful if someone does not want to use Git.

### Step 1: Download the ZIP File

- Open the GitHub repository page
- Click **Code**
- Click **Download ZIP**

### Step 2: Extract the ZIP

- Go to the downloaded ZIP file
- Right-click it
- Choose **Extract All**
- Open the extracted folder

### Step 3: Open in VS Code

In VS Code:

- Click **File > Open Folder**
- Select the extracted project folder

---

## After Opening the Project

Once the project is open in VS Code, open the terminal inside VS Code:

- Click **Terminal > New Terminal**

Now make sure you are inside the project folder.

---

## Install Project Dependencies

Run this command in the terminal:

```bash
npm install
```

This will install all required packages from `package.json` into the `node_modules` folder.

---

## Run the Project Locally

After installation is complete, run:

```bash
npm run dev
```

This starts the Next.js development server.

By default, the app runs on:

[http://localhost:3000](http://localhost:3000)

Open that link in your browser to view the project.

---

## Useful Terminal Commands

### Install dependencies

```bash
npm install
```

### Start development server

```bash
npm run dev
```

### Build the project

```bash
npm run build
```

### Start production build

```bash
npm run start
```

### Run lint check

```bash
npm run lint
```

---

## If `npm` Is Not Working

That usually means **Node.js is not installed properly** or the terminal needs to be restarted after installation. Node.js must be installed from the official website before using npm commands. [web:362]

To verify installation, run:

```bash
node -v
npm -v
```

If both commands return version numbers, the installation is successful.

---

## If `git` Is Not Working

That usually means Git is either not installed or not added properly to the system path.

To verify installation, run:

```bash
git --version
```

If it shows a version number, Git is installed correctly. [web:353][web:355]

---

## If `code .` Does Not Work

This only means the VS Code command line shortcut is not available yet. You can still open the folder manually from VS Code using:

- **File > Open Folder**

VS Code also provides installer-based setup and ZIP archive setup for Windows. [web:361][web:364]

---

## Project Structure

A simple overview of the important folders and files:

```bash
app/
  components/
  lesson/[slug]/
  page.tsx

data/
  lessons.ts

types/
  index.ts
```

### Main files

- `app/page.tsx` → Homepage
- `app/lesson/[slug]/page.tsx` → Individual lesson page
- `app/components/LessonQuiz.tsx` → Quiz component
- `data/lessons.ts` → Lesson content
- `types/index.ts` → Type definitions

---

## Editing the Project

You can edit the code directly in VS Code.

For example:

- Add more lessons in `data/lessons.ts`
- Update UI in `app/page.tsx`
- Change lesson page design in `app/lesson/[slug]/page.tsx`
- Edit quiz logic in `app/components/LessonQuiz.tsx`

After saving changes, Next.js automatically updates the app in the browser while the dev server is running.

---

## Common Setup Flow

For someone using this project on their own computer, the normal process is:

1. Install **VS Code**, **Git**, and **Node.js** first. [web:353][web:362][web:364]
2. Copy the repository link.
3. Open terminal.
4. Run `git clone <repo-link>`.
5. Open the folder in VS Code.
6. Run `npm install`.
7. Run `npm run dev`.
8. Open `http://localhost:3000` in the browser.

---

## Alternative Setup Flow

If Git is not being used:

1. Download the repository ZIP from GitHub.
2. Extract it.
3. Open the folder in VS Code.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open `http://localhost:3000`.

---

## Notes

This project is intended to be simple to run and easy to understand for anyone reviewing or testing it locally. The setup steps above are written so that even a beginner can import the project into VS Code and run it on their own device.

---

## Official Links

- VS Code: [https://code.visualstudio.com/download](https://code.visualstudio.com/download) [web:364]
- Git: [https://git-scm.com/install/](https://git-scm.com/install/) [web:353]
- Node.js: [https://nodejs.org/en/download](https://nodejs.org/en/download) [web:362]

---
