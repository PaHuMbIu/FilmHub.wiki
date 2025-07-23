# 🚀 How to Run the Project

Cloning the repository

Clone the repository to your development environment (IDE):

```bash
git clone --branch dev https://github.com/LaProfessional/FilmHub.git
```

## Running the Frontend

1. Navigate to the folder:

```bash
cd frontend
```

2. Install dependencies:

```bash
npm install
```

3. Launch project:

```bash
npm run dev
```

# Starting the Local Server  
The server and database are run locally.

## Installing PostgreSQL  
Download and install PostgreSQL from the [official website](https://www.postgresql.org/download/).

Database connection credentials:

Login:  
```bash
la-professional-user
```
Password:
```bash
la-professional-password
```
Port:
```bash
5432
```

## Environment Variables Setup

In your IDE:
1. Locate the `.env.example` file in the `backend` folder.
2. Rename it to `.env`.
3. Paste the following code:

```env
DB_NAME='la-professional'
DB_USER='la-professional-user' # Ваш username в postgres
DB_PASSWORD='la-professional-password' # Ваш пароль в postgres
DB_PORT=5432
DB_HOST='localhost'
DB_DIALECT='postgres'

SERVER_PORT=4444
ADMINER_PORT=4490
```

## Starting the Backend Server

1. Navigate to the `src` folder inside `backend`:

```bash
cd backend/src
```

2. Install dependencies:

```bash
npm i
```

3. Perform migrations:

```bash
npm run migration
```

4. Launch server:

```bash
npm run dev
```

After this, the frontend and backend should be running and ready to work locally.

# Running the Backend Server via Docker

## Installing Docker Desktop  
Download and install Docker Desktop from the [official website](https://www.docker.com/products/docker-desktop/).

## Creating the Container

1. Navigate to the `backend` folder:

```bash
cd backend
```

2. Create a `.env` file with the following variables:

```env
DB_NAME=la-professional
DB_USER=la-professional-user
DB_PASSWORD=la-professional-password
DB_PORT=5432
DB_HOST=db
DB_DIALECT=postgres

SERVER_PORT=4444
ADMINER_PORT=4490
```

3. Navigate to the `backend/src` folder

```bash
cd backend/src
```

3. Create a `.env` file with the following variables:

```env
NITRO_DB_NAME=la-professional
NITRO_DB_USER=la-professional-user
NITRO_DB_PASSWORD=la-professional-password
NITRO_DB_PORT=5432
NITRO_DB_HOST=db
NITRO_DB_DIALECT=postgres

NITRO_AUTH_SALT_ROUNDS=10
NITRO_AUTH_TOKEN_HASH_LONG=secret
NITRO_AUTH_TOKEN_HASH=secret
NITRO_AUTH_REFRESH_MAX_AGE=604800
```

**You can configure your environment variables — there is a `.env.example` file in the `backend/` directory with a guide on setting up the environment.**

4. Navigate to the `backend` folder:

```bash
cd backend
```

5. Start building the container with the command:

```bash
docker compose build
```

6. Start the container

```bash
docker compose up
```

**After this, you should see active containers in your Docker Desktop application.**
