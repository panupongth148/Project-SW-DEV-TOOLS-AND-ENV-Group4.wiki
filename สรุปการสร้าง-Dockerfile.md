## สรุปการสร้าง Dockerfile

## Frontend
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

7.
```
FROM nginx:stable-alpine as production-stage
```

8.
```
COPY --from=build-stage /app/dist /usr/share/nginx/html
```

9.
```
EXPOSE 8080
```

10.
```
CMD ["nginx", "-g", "daemon off;"]
```


## Backend

1.กำหนด Base Image ที่จะใช้ภายใน Container
```
FROM node:16.13.2-alpine
```

2.กำหนด Working Directory เพื่อใช้เป็น Default Location ที่จะใช้คำสั่งต่าง ๆ ภายใน Dockerfile
```
WORKDIR /app
```

3.คัดลอกไฟล์ทั้ง package.json และ package-lock.json เข้าไปยัง Working Directory ที่กำหนดไว้
```
COPY ["package.json", "package-lock.json", "./"]
```

4.เข้าไปยัง Working Directory แล้ว จะทำการรันคำสั่ง npm install เพื่อติดตั้ง Dependencies
```
RUN npm install
```

5.หลังจากทำการติดตั้ง Dependencies ต่าง ๆ เรียบร้อยแล้ว จะทำการคัดลอก Source code ทั้งหมดเข้าไปยังโฟลเดอร์ app
```
COPY ./app
```

6.ระบุ Port ภายใน Container ว่าจะให้ทำงานที่ Port 3000
```
EXPOSE 3000
```

7.กำหนดคำสั่งสำหรับรัน Container Image
```
CMD [ "npm", "start" ]
```