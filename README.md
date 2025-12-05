# React + Redux Example App

[![RealWorld Frontend](https://img.shields.io/badge/realworld-frontend-%23783578.svg)](http://realworld.io)

## Overview

This is a React + Redux reference implementation for testing module assignments. The codebase demonstrates real-world patterns including CRUD operations, JWT authentication, advanced state management, and adheres to the [RealWorld](https://github.com/gothinkster/realworld-example-apps) API specification.

> **Note:** This frontend is configured to connect exclusively to a local [golang-gin-realworld-example-app](../golang-gin-realworld-example-app) backend and does not connect to any remote APIs.

## Background

Originally created in response to this [GitHub issue](https://github.com/reactjs/redux/issues/1353). This version has been adapted specifically for module assignment testing with a local Go backend.

## Installation

### Prerequisites

- Node.js (v14 or higher)
- npm (v6 or higher)
- Go backend running locally (see [Running the Backend](#running-the-full-stack) section)

### Quick Start

1. Clone this repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm start
   ```

The application will automatically open at `http://localhost:4100`.

### Port Configuration

The development server runs on port **4100** by default (instead of the standard React port 3000) to avoid conflicts with other local backends such as Node.js or Rails.

To configure the port, use one of the following methods:

**Option 1: Update `package.json` scripts**
Modify the PORT environment variable in the scripts section. This project uses [cross-env](https://github.com/kentcdodds/cross-env) for cross-platform environment variable compatibility.

**Option 2: Use `.env` file (Recommended)**
Create a `.env` file in the project root:

```
PORT=4100
```

This `.env` file is excluded from version control and is suitable for storing API keys and other sensitive configuration. For detailed information, refer to [dotenv](https://github.com/motdotla/dotenv) and [Create React App environment variables](https://github.com/facebookincubator/create-react-app/blob/master/packages/react-scripts/template/README.md#adding-development-environment-variables-in-env) documentation.

> **Note:** If a `.env` file is present, remove the PORT variable from the `package.json` scripts section, as dotenv will not override already-set environment variables.

## Backend Setup

This application requires a local backend service to function. The frontend communicates with the backend through a REST API.

### API Configuration

- **Backend Service:** golang-gin-realworld-example-app
- **API Base URL:** `http://localhost:8080/api`
- **Configuration Location:** `src/agent.js` (API_ROOT variable)
- **CORS Requirement:** Backend must have CORS middleware configured to accept requests from `http://localhost:4100`

### Running the Full Stack

To run the complete application stack locally, follow these steps in order:

#### 1. Start the Go Backend

From the parent directory:

```bash
cd ../golang-gin-realworld-example-app
go run hello.go
```

The backend will start on `http://localhost:8080` and serve API endpoints at `http://localhost:8080/api`.

#### 2. Start the React Frontend

From this directory:

```bash
npm start
```

The frontend will start on `http://localhost:4100`.

#### 3. Verify Connectivity

Once both services are running, verify that the frontend can communicate with the backend. The application should successfully load articles and user data from the API.

**Troubleshooting CORS Issues:**
If you encounter CORS errors, ensure the Go backend has CORS middleware properly configured to accept requests from the frontend origin. Refer to the backend's README for configuration details.

## Features

### Core Functionality

**Authentication & User Management**

- User registration and login via JWT (JSON Web Tokens)
- Token storage in browser localStorage
- Logout functionality via settings page
- User profile management and settings updates

**Article Management**

- **Create:** Compose and publish new articles
- **Read:** View individual articles with markdown rendering
- **Update:** Edit existing articles (author only)
- **Delete:** Remove articles (author only)
- Pagination support for article lists
- Article favoriting system
- Follow/unfollow other users

**Comments**

- **Create:** Add comments to articles
- **Read:** View comment sections on articles
- **Delete:** Remove comments (comment author only)
- Real-time comment rendering

**Content Discovery**

- Global article feed
- Personalized user feed
- Tag-based article filtering
- Paginated article browsing
- User profile pages with authored and favorited articles

### Page Structure

| Page         | Route                                         | Features                                                              |
| ------------ | --------------------------------------------- | --------------------------------------------------------------------- |
| **Home**     | `/#/`                                         | Tag list, article feed (Global/Personal/By Tag), pagination           |
| **Sign In**  | `/#/login`                                    | JWT authentication, token storage                                     |
| **Sign Up**  | `/#/register`                                 | User registration, JWT token creation                                 |
| **Settings** | `/#/settings`                                 | User profile updates, logout functionality                            |
| **Editor**   | `/#/editor`<br/>`/#/editor/:slug`             | Create new articles or edit existing ones                             |
| **Article**  | `/#/article/:slug`                            | Article content, markdown rendering, comments, delete option (author) |
| **Profile**  | `/#/@:username`<br/>`/#/@:username/favorites` | User information, authored articles, favorited articles               |
