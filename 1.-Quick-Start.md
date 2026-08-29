# Quick Start

This guide will walk you through getting **Sov-serverside** running on your local machine or a VPS.

---

# Prerequisites

Before you begin, ensure you have the following:

- **Go 1.21+** (or later versions)
- A terminal / command line interface

## 1. Clone the Repository

Start by cloning the project to your local machine:

```bash
git clone https://github.com/BKYJX/Sov-serverside.git
cd Sov-serverside
```

## 2. Clean up Dependencies

Run the following command to initialize the Go module dependencies:

```bash
go mod tidy
```

## 3. Run the Server

Use the following command to launch the server:

```bash
go run main.go -port=8443 -dir=./data -admin=admin_name -admin-pass=your_password
```

> **Note**: The `-admin` and `-admin-pass` parameters are used to initialize the first administrator. This admin will automatically be written to `admins.txt` and `members.txt`.

## 4. Verify the Server

Once the server is running, test it using the classic `curl` method:

**Health Check:**

```bash
curl -X GET http://localhost:8443/health
```

Expected Response:

```json
{
  "status": "ok",
  "name": "group_name",
  "memberCount": 1
}
```

## 5. Docker Deployment (Optional)

If you prefer to deploy via Docker, follow these steps:

```bash
docker build -t sov-serverside .
docker run -d -p 8443:8443 -v $(pwd)/data:/data sov-serverside -port=8443 -dir=/data -admin=alice -admin-pass=your_password
```

---

## Troubleshooting

If you encounter any issues while running the server:

- **Check Node Version**: Ensure you have Go 1.21+ installed.
- **Path Issues**: Make sure your `-dir` parameter points to a writable path.
- **Password Security**: Any password used must be at least 6 characters long.

---

## Next Steps

Now that your server is running, check out the [API Reference](api-reference) to start adding members and sending encrypted messages.