# HarmonyRoom

پلتفرم کلاس مجازی و وبینار، متن‌باز و قابل توسعه

## راه‌اندازی سریع

۱. Docker و git را نصب کنید.
۲. این پروژه را کلون و اجرا کنید:
```bash
git clone https://github.com/hedyehhabibi/HarmonyRoom.git
cd HarmonyRoom
docker-compose -f devops/docker-compose.yml up --build
```
۳. برنامه در آدرس‌های زیر دردسترس خواهد بود:
- فرانت: [http://localhost:3000](http://localhost:3000)
- بک‌اند: [http://localhost:4000](http://localhost:4000)

---

## دایرکتوری‌ها
- backend: سرویس API و مدیا
- frontend: کلاینت وب با React
- devops: ابزار استقرار
- docs: مستندات و معماری پروژه

---

## مشارکت
پذیرای مشارکت توسعه‌دهندگان و علاقمندان به نرم‌افزارهای کلاس مجازی هستیم!version: '3.8'
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: harmony
      POSTGRES_PASSWORD: supersecret
      POSTGRES_DB: harmonyroom
    restart: unless-stopped
    networks:
      - harmony_net
  backend:
    build: ../backend
    env_file:
      - ../backend/.env
    depends_on:
      - db
    networks:
      - harmony_net
    ports:
      - "4000:4000"
  frontend:
    build: ../frontend
    networks:
      - harmony_net
    ports:
      - "3000:80"
    depends_on:
      - backend
volumes:
  dbdata:
networks:
  harmony_net:
    driver: bridgeFROM node:20 as build
WORKDIR /app
COPY package*.json ./
RUN yarn
COPY . .
RUN yarn build
FROM nginx:stable
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80FROM node:20
WORKDIR /app
COPY package*.json ./
RUN yarn
COPY . .
EXPOSE 4000
CMD ["yarn", "start:prod"]# معماری HarmonyRoom

## تکنولوژی‌ها
- Backend: NestJS (Node.js)
- Frontend: React
- Media: WebRTC, Mediasoup/Jitsi قابل افزودن
- پایگاه داده: PostgreSQL
- DevOps: Docker Compose, Nginx

## دیاگرام ساده
[Client] <-> [React Frontend] <-> [Node Backend] <-> [Postgres]
                                     |
                                [Media Server]
---
## توضیحات توسعه بیشتر داخل هر دایرکتوری قرار دارد.name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Build backend
      run: |
        cd backend
        yarn || npm install
        yarn build || npm run build
    - name: Build frontend
      run: |
        cd frontend
        yarn || npm install
        yarn build || npm run buildgit init
git add .
git commit -m "Initial HarmonyRoom infrastructure"
git remote add origin https://github.com/hedyehhabibi/HarmonyRoom.git
git push -u origin main# Harmony-room-
