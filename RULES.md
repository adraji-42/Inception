## General Rules

- The entire project must be done inside a Virtual Machine.
- All configuration files for the project must be placed inside a `srcs/` folder.
- A `Makefile` is required at the root of the repository to build the Docker images using `docker-compose.yml` and set up the entire application.
- You must use `docker compose`.
- Each service must run in a dedicated container.
- Each Docker image must have the exact same name as its corresponding service.
- Each container must be built from either the penultimate stable version of **Alpine** or **Debian**.
- You must write your own `Dockerfile` for each service (one per service), called in `docker-compose.yml` via the `Makefile`.
- Containers must automatically restart in case of a crash.
- No passwords, API keys, or credentials may appear in any `Dockerfile` or be pushed to the Git repository (must be ignored by Git).
- Using environment variables is mandatory, and storing them in a `.env` file (`srcs/.env`) is mandatory.
- Using Docker `secrets` is strongly recommended for confidential information.

## Mandatory Services & Infrastructure

### Need To Do
- **NGINX container:**
  - Must support **TLSv1.2** or **TLSv1.3** only.
  - Must be the **only entrypoint** into the infrastructure via **port 443** only.
- **WordPress container:**
  - Contains **WordPress + php-fpm** (installed and configured) only, without NGINX.
  - Must have at least **two users** in the WordPress database, one of whom is an **administrator**.
  - The administrator's username **must not** contain `admin`, `Admin`, `administrator`, or `Administrator` (e.g., `admin`, `administrator`, `Administrator`, `admin-123` are forbidden).
- **MariaDB container:**
  - Contains **MariaDB** only, without NGINX.
- **Persistent Storage (Volumes):**
  - One volume for the WordPress database.
  - One volume for the WordPress website files.
  - Both must be **Docker named volumes** (bind mounts are forbidden).
  - Both named volumes must be configured so their data ends up in `/home/<login>/data` on the host machine (replace `<login>` with your username).
- **Networking & Domain:**
  - A custom `docker-network` connecting the containers (`networks` line must be present in `docker-compose.yml`).
  - Configure the domain name `<login>.42.fr` to point to your local IP address.

### Strictly Forbidden
- Pulling ready-made Docker images or using services such as DockerHub (except base `Alpine` or `Debian` images).
- Using the `latest` image tag.
- Using `bind mounts` for the two persistent storages.
- Using `network: host` (or `network_mode: host`), `--link`, or `links:`.
- Starting containers or entrypoints with infinite loops or hacky patches (`tail -f`, `bash`, `sleep infinity`, `while true`).
- Hardcoding passwords in `Dockerfile`s or exposing any credentials/secrets in the Git repository.

### Need to Study
- Docker Engine (`cgroups` & `namespaces`).
- `Dockerfile` best practices & `PID 1` (foreground processes vs daemons).
- Docker Compose, Docker Networking, and Docker Named Volumes.
- NGINX, SSL/TLS (TLSv1.2 / TLSv1.3), and reverse proxy.
- WordPress, `php-fpm`, and FastCGI.
- MariaDB administration.
- Environment variables (`.env`) and Docker Secrets.

## Documentation Requirements (Root of Repository)

### `README.md` (Must be in English)
- **First line (italicized):** `*This project has been created as part of the 42 curriculum by <login1>[, <login2>[, <login3>[...]]].*`
- **Description:** Presents the project, its goal, overview, main design choices, use of Docker, included sources, and explicit comparisons between:
  - Virtual Machines vs Docker
  - Secrets vs Environment Variables
  - Docker Network vs Host Network
  - Docker Volumes vs Bind Mounts
- **Instructions:** Compilation, installation, and execution steps.
- **Resources:** Classic references (docs, articles, tutorials) + explicit description of how AI was used (which tasks and which parts of the project).

### `USER_DOC.md` (Markdown, Root)
- Explain what services are provided by the stack.
- How to start and stop the project.
- How to access the website and the WordPress administration panel.
- How to locate and manage credentials.
- How to check that the services are running correctly.

### `DEV_DOC.md` (Markdown, Root)
- How to set up the environment from scratch (prerequisites, configuration files, secrets).
- How to build and launch the project using the `Makefile` and Docker Compose.
- Relevant commands to manage containers and volumes.
- Where the project data is stored and how it persists.

## Bonus Part

- Evaluated **only** if the mandatory part is 100% complete and works without any malfunctions.
- Each bonus service must have its own `Dockerfile`, run in its own dedicated container, and use a dedicated volume if needed (extra ports may be opened).
- **Available Bonus Services:**
  - **Redis cache** configured for the WordPress website.
  - **FTP server** container pointing to the WordPress website volume.
  - **Simple static website** written in any language **except PHP** (e.g., showcase or resume site).
  - **Adminer** container for database management.
  - **One useful service of your choice** (must be justified during defense).

## Submission & Peer-Evaluation

- Only files inside the Git repository will be evaluated (double-check folder/file names and `.gitignore`).
- Be prepared to perform a brief live modification during evaluation (e.g., minor behavior change, script/config tweak, or small feature addition) to demonstrate real understanding.
