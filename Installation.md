## Production

> **Prerequisites**
>
> git  
> **Docker** (20+ recommended)  
> **Docker Compose**

### 1️⃣ Clone the repository

```
git clone https://github.com/wiskiv1/SMA-containerized.git
```

### 2️⃣ Configure environment variables

make a `.env` file based on example.env in the project root

### 3️⃣ Build and start the containers

```
docker compose build
docker compose up -d
```

### 4️⃣ Access the application

- Next.js UI (local browser)  
  http://localhost:4040 (port can be changed in docker-compose.yml)
- Accessing from a different device
  - get IP address using ``ifconfig -a`` or ``ipconfig``  
  - browse to http://[server-ip]:4040 on a different device (that is connected to the same WIFI network)
- Worker API  
  Internal only (not exposed publicly)

### Stop the application

```
docker compose down
```

## development

⚠️ This is optional and intended for contributors.

> **Prerequisites**
>
> **Node.js** (18+)  
> **npm** or other package manager
> 
> **nodemon** for running dev:worker  
> **concurrently** to run both node-worker and nextjs at once

### 1️⃣ install dependencies

```
npm ci
```

### 2️⃣ Run both services

separately

```
npm run dev:worker
npm run dev:nextjs
```

or together

```
npm run dev
```