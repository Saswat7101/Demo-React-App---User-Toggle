# React Complete Guide - User Demo App

This is a React demo application that explores various React concepts and best practices. The project demonstrates state management, context usage, component lifecycle methods, error boundaries, and component conversions.

## Features

Based on the development commits, this app includes:

- **State Management**: Working with state and events in React components.
- **Component Lifecycle Methods**: Using lifecycle methods to manage component state.
- **Context API**: Implementing context in class-based components for state sharing.
- **Error Boundaries**: Adding an ErrorBoundary component to handle errors in state management.
- **Component Conversion**: Converting function components to class components.
- **User Finder Component**: A new component for finding and displaying users.
- **User Management**: Displaying a list of users with dummy data.

## Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd user-demo-app
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

The app will run on `http://localhost:3000`.

## Usage

This demo app showcases a simple user management interface. It includes:

- A list of dummy users (Max, Manuel, Julie)
- A UserFinder component to search/filter users
- Error handling with an ErrorBoundary
- State management using React Context

The app demonstrates practical implementations of React concepts as explored through the commit history.

## Technologies Used

- React 19.0.0
- React DOM 19.0.0
- React Scripts 5.0.1
- Testing Library (Jest DOM, React, User Event)
- Web Vitals

## Scripts

- `npm start`: Runs the app in development mode
- `npm build`: Builds the app for production
- `npm test`: Launches the test runner
- `npm eject`: Ejects from Create React App (irreversible)

## Project Structure

```
src/
├── components/
│   ├── ErrorBoundary.js
│   ├── User.js
│   ├── UserFinder.js
│   ├── Users.js
│   └── *.module.css
├── store/
│   └── users-context.js
├── App.js
├── index.js
└── index.css
```

## Contributing

This is a demo project for learning React concepts. Feel free to explore and modify the code to understand different React patterns.
