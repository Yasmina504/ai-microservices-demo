FROM node:18

# تحديد فولدر العمل داخل الكونتينر
WORKDIR /app

# نسخ ملفات الباكيج وتثبيت الـ dependencies
COPY package.json .
RUN npm install

# نسخ باقي الملفات
COPY . .

# تحديد الـ command اللي يشغل السيرفر
CMD ["node", "app.js"]

