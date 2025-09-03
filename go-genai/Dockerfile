# استخدم صورة Go الرسمية
FROM golang:1.20

# تحديد مكان العمل داخل الكونتينر
WORKDIR /app

# نسخ go.mod و go.sum (لو موجودين) وتنزيل التبعيات
COPY go.mod go.sum ./
RUN go mod download

# نسخ باقي الملفات
COPY . .

# بناء التطبيق
RUN go build -o main .

# تشغيل التطبيق
CMD ["./main"]

