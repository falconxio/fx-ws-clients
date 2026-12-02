# syntax=docker/dockerfile:1
FROM golang:1.22-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# Only ws_client.go is built: ws_order_client.go also defines main() and imports
# the private github.com/falconxio/falcon/utils package, so it can't build here.
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/ws_client ws_client.go

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/ws_client /app/ws_client
USER nonroot:nonroot
ENTRYPOINT ["/app/ws_client"]
