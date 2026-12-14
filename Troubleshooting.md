## 1.
Environment: Windows, Docker Desktop (WSL 2), Git Bash, Docker CLI, docker hand-on exercises, 2026-12-12

Problem: docker run failed to start the web container; host port 8080 could not be published.

Error message: Error response from daemon: ports are not available: exposing port TCP 0.0.0.0:8080 -> 127.0.0.1:0: listen tcp 0.0.0.0:8080: bind: An attempt was made to access a socket in a way forbidden by its access permissions.

Cause: Port 8080 is likely inside a Windows reserved (excluded) port range. Hyper-V / WSL 2 / WinNAT reserves these ranges, often different ones after each reboot. Windows forbids binding to them even when no program uses the port.

Solution:
1. Check reserved ranges: "netsh interface ipv4 show excludedportrange protocol=tcp"
2. Remove the container that was created but not started: "docker rm web"
3. Re-run with a host port outside those ranges: "docker run -d --name web -p 8888:80 nginx:alpine"

Workaround: Keep port 8080 by restarting WinNAT in an admin terminal: "net stop winnat" then "net start winnat" (briefly drops Docker/WSL networking; the port may be reserved again after a reboot).

Verification: "docker ps" shows "0.0.0.0:8888->80/tcp" for web; http://localhost:8888 shows the nginx welcome page.

Notes: Docker printed a container ID because the container was created before the port bind failed, so "docker rm web" is needed before reusing the name. Only the host side (left number) needs to change; the container port stays 80.

## 2, 