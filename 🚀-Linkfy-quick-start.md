> [!NOTE]
> First, clone the example file and rename it as .env to set the environment variables:
```bash 
cp env.example .env 
```

# Frontend: dependencies and server 🎨 

### Install frontend dependencies
Navigate to the frontend folder and install the packages:

```bash
cd client
yarn install
```

### Start the development server
With everything installed, run:

```bash
yarn run dev
```

# Backend: dependencies and server 🖥️

### Install backend dependencies
From the root `(linkfy/)`:

```bash
yarn install
```

### Starts NestJS server in development mode
With everything installed, run:

```bash
yarn run nest:dev
```