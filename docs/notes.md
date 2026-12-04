# Project Notes

## Biggest Docker Issue & How I Solved It

- **Problem:** While setting up and running the multi-container environment (`frontend` and `backend`) with Docker Compose, I ran into directory/compose execution issues and leftover/orphan container warnings when restarting or rebuilding services.
- **Solution:** I ensured commands were executed inside the project root directory containing `docker-compose.yml`, used `docker compose up --build` / `docker compose down` properly, and added container `healthcheck` configurations along with `depends_on` (`condition: service_healthy`) so services start reliably.

The project uses Docker to containerize the React frontend and NestJS backend.

Docker Compose is used to build and run both services together.

During the project, I learned how to work with Dockerfiles, images, containers, ports, and multi-stage builds.

## Git and GitHub Lessons

The most important lesson I learned was maintaining a clean, traceable history using meaningful commits, branches, and Pull Requests.

I learned that:
- Each commit records a specific, logical set of changes.
- Clear commit messages make project history easier to understand and audit.
- Git helps track changes and return to previous versions.
- GitHub provides an online repository for sharing and managing project code.
- Pull Requests allow changes to be reviewed and merged into the main branch.
- GitHub Actions supports automated checks and workflows.

## Assignment #3 – Deployment Experience

### Deployment Environment

The project was deployed using GitHub Codespaces as a cloud-based Linux environment, with the instructor's approval.

I cloned the project repository and used Docker Compose to build and run the frontend and backend services.

### Deployment and Verification

- Verified that Git and Docker were installed.
- Cloned the project from GitHub.
- Built and started the containers using `docker compose up --build -d`.
- Checked the container status using `docker compose ps`.
- Verified that both frontend and backend containers were running and healthy.
- Opened the frontend using the GitHub Codespaces forwarded port (8000) and confirmed that the website loaded successfully.

## Challenges and Solutions

- **VPS Provider Access:** I faced difficulties accessing the recommended Claw Cloud platform. After receiving the instructor's approval, I used GitHub Codespaces instead.
- **Docker Deployment:** I used Docker Compose to build and run both services together.
- **Container Verification:** I used Docker Compose status and health checks to verify that the containers were working correctly.

## Future Improvements

- Add a persistent database for user accounts.
- Improve API validation and error handling.
- Add automated tests.
- Improve container health checks and deployment configuration.
- Deploy the application to a dedicated VPS in the future.