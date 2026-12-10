FROM golang:1.27-alpine@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS builder
WORKDIR /app
COPY go.mod ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o downstream .

FROM ghcr.io/cujarrett/base-distroless:static-debian13@sha256:b85edd82c7506a96dcecb0853fd3001c3e79a5eca47fe30c92eded5ee82a2a6a
COPY --from=builder /app/downstream /downstream
EXPOSE 8080 9090
ENTRYPOINT ["/downstream"]
