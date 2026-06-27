# SETUP INSTRUCTIONS

1. Come to the root folder of the project
2. Verify this two docker files are there
3. Run - docker-compose up -d
4. If any errors fix that and make docker container up
5. Open browser → `http://localhost:9000` → login `admin` / `admin`
6. Click **Create Project → Local project**
7. Enter a project name (e.g., `my-node-app`) — the project key auto-fills, keep it
8. Click **Next → Locally**
9. Generate a token → give it any name → click **Generate** → **copy the token**
10. Back to the repo
11. Create a file named `sonar-project.properties`: as shown here
12. Update the projectKey, Name and token as per got from sonarqube
13. Then run the command: docker run --rm -v "${PWD}:/usr/src" -w /usr/src sonarsource/sonar-scanner-cli
14. So this repo gets connected to localhost sonarQube
15. Can see errors there
16. Fix that locally
17. And rerun the same command
18. Changes will reflect there