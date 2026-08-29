# FAQ (Sov-serverside)

## Deployment

**Q: Do I need a powerful computer to run the server?**
A: No. The server is written in Go, making it extremely lightweight. It can run smoothly on a Raspberry Pi, a small VPS, or even an old laptop.

**Q: Can I run the server in Docker?**
A: Yes. We provide a `Dockerfile` and you can deploy the server in a standard container environment. Refer to the [Docker Deployment](docker-deployment) page for more details.

**Q: Can I change the group name?**
A: The group name is stored in `serverinfo/name.txt`. You can edit this file directly when the server is not running to update the group name.

**Q: How do I back up my data?**
A: Your data is stored in the directory specified by the `-dir` parameter. To back up, simply stop the server and copy the entire directory to a safe location.

## Authentication

**Q: How are passwords stored?**
A: All passwords are stored as Bcrypt hashes with cost=12 in the `serverinfo/passwords/` directory.

**Q: What is the procedure if I forget a member's password?**
A: As the admin, you can use the `POST /members/set-password` endpoint to reset any member's password. However, as this is a self-hosted system, you are responsible for managing passwords.

**Q: What happens after 5 failed login attempts?**
A: The server enforces a brute-force protection measure and will automatically impose a 5-second delay after 5 consecutive failed attempts for the same user.

## API & Data

**Q: Do I need to decrypt the messages?**
A: No. The server is a **zero-knowledge** system. It stores and forwards encrypted data. It is physically impossible for the server to decrypt the message content.

**Q: What is the criteria to join a group?**
A: To join, a user must submit an application, and it must be approved by an admin first. The server tracks pending applications in `unverified_members.txt`.

**Q: Do I need to secure the path when downloading files?**
A: Yes. The file download endpoint uses strict validation to prevent path traversal attacks. Always download using the provided `path` parameter and never include malicious file names like `../`.