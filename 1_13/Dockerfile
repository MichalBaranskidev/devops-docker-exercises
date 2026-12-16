FROM golang:1.21-alpine

WORKDIR /usr/src/app

COPY . .

RUN go mod download && go build -o backend .

EXPOSE 8080

CMD ["./backend"]
