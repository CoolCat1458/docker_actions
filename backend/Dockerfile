# ---------- Этап 1: сборка ----------
FROM golang:1.22-alpine AS builder

WORKDIR /build

# Копируем ВСЁ сразу (go.mod + main.go), чтобы go mod tidy видел импорты
COPY . .

# Генерируем go.sum и скачиваем зависимости
RUN go mod tidy

# Собираем статический бинарник
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/app ./main.go

# ---------- Этап 2: исполнение ----------
FROM gcr.io/distroless/static-debian12:nonroot

WORKDIR /app
COPY --from=builder /out/app /app/app

EXPOSE 8080

ENTRYPOINT ["/app/app"]
