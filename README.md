# Running SonarScanner with Docker

Since you're using Docker, you don't actually "install" SonarScanner in the traditional sense. Instead, you pull the official Docker image and run it as a container that mounts your local source code. This keeps your local machine clean of Java dependencies.

## 1. Prerequisites

Before running the scanner, ensure you have the following from your remote SonarQube server:

- **Server URL:** e.g., `https://sonarqube.yourcompany.com`
- **Authentication Token:** Generated in SonarQube under **My Account > Security**.
- **Project Key:** The unique identifier for your project.

---

## 2. Pull the SonarScanner Image

Open your terminal and pull the latest official CLI image:

```bash
docker pull sonarsource/sonar-scanner-cli
```

---

## 3. Run the Scan

Navigate to the **root directory** of the project you want to scan. Run the following command (replace the placeholders with your actual data):

```bash
docker run \
    --rm \
    -e SONAR_HOST_URL="https://your-remote-server-url.com" \
    -e SONAR_SCANNER_OPTS="-Dsonar.projectKey=your_project_key" \
    -e SONAR_TOKEN="your_generated_token" \
    -v "$(pwd):/usr/src" \
    sonarsource/sonar-scanner-cli
```

### Command Breakdown

| Flag | Description |
|------|-------------|
| `--rm` | Automatically deletes the container once the scan is finished. |
| `-e SONAR_HOST_URL` | Tells the scanner where your remote server lives. |
| `-e SONAR_SCANNER_OPTS` | Used to pass the **Project Key**. You can also include other parameters here like `-Dsonar.sources=.`. |
| `-e SONAR_TOKEN` | Your secret token for authentication. |
| `-v "$(pwd):/usr/src"` | Bind-mounts your current local directory to `/usr/src` inside the container so the scanner can see your code. |

---

## 4. Alternative: Using a `sonar-project.properties` File

If you don't want to type long commands every time, create a file named `sonar-project.properties` in your project root:

```ini
sonar.projectKey=my_cool_project
sonar.sources=.
sonar.host.url=https://your-remote-server-url.com
sonar.login=your_generated_token
```

Then, you can run a much simpler Docker command:

```bash
docker run --rm -v "$(pwd):/usr/src" sonarsource/sonar-scanner-cli
```

---

## Troubleshooting Tips

- **Network Access:** Since the scanner is inside a Docker container, ensure your local machine's Docker engine can reach the remote server's URL (watch out for VPNs or strict firewalls).
- **Permissions:** If you encounter permission errors on Linux, you might need to fix the ownership of the files or run the container with a specific user ID using `--user "$(id -u):$(id -g)"`.
- **Self-Signed Certificates:** If your remote SonarQube server uses a self-signed SSL certificate, you may need to mount your CA certificate into the container's trust store. Typically, it's easier to ensure the remote server has a valid, trusted CA certificate.
