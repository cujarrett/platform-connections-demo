FROM golang:1.27-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS builder
WORKDIR /app
COPY go.mod ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o downstream .

FROM ghcr.io/cujarrett/base-distroless:static-debian13@sha256:7b1b08d2682dd148a8865a2dfd31259bb59d6f319edfcb079d1cc65f0228b9b3
COPY --from=builder /app/downstream /downstream
EXPOSE 8080 9090
ENTRYPOINT ["/downstream"]
