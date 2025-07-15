> [!NOTE]
> Primero, clona el archivo de ejemplo y renómbralo como .env para configurar las variables de entorno:
```bash 
cp env.example .env 
```


# Frontend: dependencias y servidor

### Instala las dependencias del frontend
Navega a la carpeta del frontend e instala los paquetes:

```bash
cd client
yarn install
```

### Arranca el servidor de desarrollo
Con todo instalado, ejecuta:

```bash
yarn run dev
```

# Backend: dependencias y servidor

### Instala las dependencias del backend
Desde la raíz `(linkfy/)`:

```bash
yarn install
```

### Arranca el servidor NestJS en modo desarrollo
Con todo instalado, ejecuta:

```bash
yarn run nest:dev
```