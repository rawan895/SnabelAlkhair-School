# Project Notes

## Biggest Docker Issue & How I Solved It
- Problem: While setting up and running the multi-container environment (`frontend` and `backend`) with Docker Compose, I ran into directory/compose execution issues and leftover/orphan container warnings when restarting or rebuilding services.
- Solution: I ensured commands were executed inside the project root directory containing `docker-compose.yml`, used `docker compose up --build` / `docker compose down` properly, and added container `healthcheck` configurations along with `depends_on` (`condition: service_healthy`) so services start reliably.

## Most Important Git & GitHub Lesson
The most important lesson I learned was maintaining a clean, traceable history using meaningful commits, branches, and Pull Requests:
- Each commit records a specific, logical set of changes.
- Clear commit messages make project history easier to read and audit.
- Git allows tracking changes and reverting safely when issues occur.
- GitHub enables structured collaboration, CI checks (GitHub Actions), and Pull Request workflows.

## Future Improvements
- Add a persistent database for user accounts.
- Improve API validation and error handling.
- Add automated tests.
- Expand health check monitoring and deployment configuration.
