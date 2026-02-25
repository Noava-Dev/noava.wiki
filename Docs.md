# Documentation Setup (Docusaurus)

Our project uses [Docusaurus](https://docusaurus.io/) for our documentation. The docs live directly inside the frontend repository, and we use `concurrently` to run both the frontend app and the documentation site at the same time with a single command.

Here is how to get everything installed and running locally.

## Getting Started

To set up the project, you need to install the dependencies for both the main frontend application and the nested Docusaurus application. 

Open your terminal and run the following commands:

1. Navigate to the frontend directory:
   ```bash
   cd frontend
2. Install the frontend dependencies:
   ```bash
   npm install
3. Navigate into the nested docs folder:
   ```bash
   cd docs
4. Install the Docusaurus dependencies::
   ```bash
   npm install
5. Navigate back to the root frontend directory:
   ```bash
   cd ..

## Running the Project
Once all dependencies are installed, make sure you are in the `frontend` directory and start the development server:
   ```bash
   npm run dev
   ```
Thanks to `concurrently`, this single command will boot up both your frontend application and the Docusaurus development server side-by-side. Check your terminal output for the exact localhost ports they are running on.

## Troubleshooting
If you are working inside the docs folder and notice weird TypeScript errors or your IDE struggling to pick up the Docusaurus types, the TypeScript server likely just got out of sync.

Fix: Restart your typescript server.
1. Open the vscode Command Palette (`Cmd + Shift + P` on Mac and `Ctrl + Shift + P` on Windows)
2. Type and select: `TypeScript: Restart TS server`

This should clear up any lingering type errors right away
