## สรุปการสร้าง Dockerfile

## Frontend
1.
```
```

2.
```
```

3.
```
```

4.
```
```

5.
```
```

6.
```
```

7.
```
```

8.
```
```

9.
```
```

10.
```
```

11.
```
```

12.
```
```

13.
```
```

## Backend
1.
```
FROM node:lts-alpine as build-stage
```

2.
```
WORKDIR /app
```

3.
```
COPY package*.json ./
```

4.
```
RUN npm install
```

5.
```
COPY . .
```

6.
```
RUN npm run build
```