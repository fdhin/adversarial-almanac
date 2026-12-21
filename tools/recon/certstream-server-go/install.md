---
parent: certstream-server-go
---

# Install — certstream-server-go

## From precompiled binaries

Download the latest release binary from the GitHub releases page for your platform:

```
curl -LO https://github.com/d-Rickyy-b/certstream-server-go/releases/latest/download/certstream-server-go-linux-amd64
chmod +x certstream-server-go-linux-amd64
mv certstream-server-go-linux-amd64 certstream-server-go
```

## From source

Requires Go:

```
git clone https://github.com/d-Rickyy-b/certstream-server-go.git
cd certstream-server-go
go build -o certstream-server-go .
```

## Docker

Pull and run the published image:

```
docker pull 0rickyy0/certstream-server-go
docker run -p 8080:8080 0rickyy0/certstream-server-go
```

## Configuration

Copy the sample config to customise CT log sources and server settings:

```
cp config.sample.yaml config.yaml
```
