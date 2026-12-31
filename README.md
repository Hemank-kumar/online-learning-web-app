# Web Dev Academy

This is a single-page application that serves as a comprehensive reference guide for web developers. It covers various topics including Frontend Development, Backend Development, React, Mobile Development, and Angular.

## File Structure

```
.
├── .gitignore
├── eslint.config.js
├── index.html
├── package-lock.json
├── package.json
├── README.md
├── vite.config.js
├── public
│   └── vite.svg
└── src
    ├── App.css
    ├── App.jsx
    ├── app.txt
    ├── index.css
    ├── main.jsx
    └── assets
        └── react.svg
```

## Dependencies

### Production Dependencies
- `lucide`: ^0.547.1
- `lucide-react`: ^0.547.0
- `react`: ^19.2.0
- `react-dom`: ^19.1.1

### Development Dependencies
- `@eslint/js`: ^9.36.0
- `@types/react`: ^19.1.16
- `@types/react-dom`: ^19.1.9
- `@vitejs/plugin-react`: ^5.0.4
- `eslint`: ^9.36.0
- `eslint-plugin-react-hooks`: ^5.2.0
- `eslint-plugin-react-refresh`: ^0.4.22
- `globals`: ^16.4.0
- `vite`: ^7.1.7

## Available Scripts

In the project directory, you can run:

- `npm run dev`: Runs the app in the development mode.
- `npm run build`: Builds the app for production to the `dist` folder.
- `npm run lint`: Lints the project files using ESLint.
- `npm run preview`: Serves the production build locally.

## How to Operate

1.  **Clone the repository:**
    ```sh
    git clone <repository-url>
    ```
2.  **Navigate to the project directory:**
    ```sh
    cd web-dev-academy
    ```
3.  **Install dependencies:**
    ```sh
    npm install
    ```
4.  **Run the application in development mode:**
    ```sh
    npm run dev
    ```
    Open [http://localhost:5173](http://localhost:5173) to view it in the browser.

## What it Does

The application provides a detailed and organized collection of topics related to web development. The main component, `App.jsx`, contains a large dataset of information covering:

-   **Frontend Development:** HTML, CSS, and related concepts.
-   **Backend Development:** Node.js, Express, MongoDB, and RESTful APIs.
-   **React:** Core concepts, hooks, state management, and routing.
-   **Mobile Development:** React Native, core components, styling, and navigation.
-   **Angular:** Core architecture, TypeScript, data binding, and services.

The application features a dark/light mode toggle and a searchable interface to easily navigate through the content.

<!-- repodoc:start -->
## Installation and setup

To set up the Web Dev Academy environment locally, follow these steps:

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd online-learning-web-app
   ```
2. Install the required dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Access the application in your browser at the address provided by the Vite development server (typically `http://localhost:5173`).

## Usage

This application serves as a knowledge base for developers. Once running, users can interact with the interface to browse structured educational content. The application includes a search functionality to filter topics across Frontend, Backend, React, Mobile, and Angular domains, and a theme toggle to switch between light and dark modes.

## Technology stack

- **Frontend:** React 19, Vite, Lucide React (for icons).
- **Development Tools:** ESLint (configured with React hooks and refresh plugins), Vite build tool, JavaScript.

## Project structure

- `src/`: Core source code including the main application logic (`App.jsx`) and entry point (`main.jsx`).
- `public/`: Static assets such as icons.
- `eslint.config.js`: ESLint configuration for code quality.
- `vite.config.js`: Configuration for the Vite build system.

## Available scripts

- `npm run dev`: Starts the Vite development server.
- `npm run build`: Compiles the project for production into the `dist` folder.
- `npm run lint`: Executes the ESLint analysis to identify code quality issues.
- `npm run preview`: Serves the built production files locally for verification.

## Prerequisites

- Node.js (Version compatible with Vite 7 and React 19 ecosystem).
- npm (Node Package Manager).
<!-- repodoc:end -->
