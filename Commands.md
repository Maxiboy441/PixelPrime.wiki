# Commands
### Build the Docker image
In the ~/Project/Project directory
`
docker build -t my-aspnet-mvc-app .
`
### Start the containers
In the ~/Project/Project directory
`
docker compose up -d
`
### See if container are running  
In the ~/Project/Project directory
`
docker compose ps
`
### Redeploy + Rebuild
On the uwuntu server, as maintainer
In the ~/Project/Project directory
`
cd PixelPrime/schoolproject-3
`
`
git checkout main
`
`
git pull
`
`
cd Project/Project
`
`
docker build -t my-aspnet-mvc-app .
`
`
docker compose restart
`
!!! To not rebuild, dont run "docker build -t my-aspnet-mvc-app ."
### Execute mysql bash command
In the ~/Project/Project directory
`
docker compose exec mysql bash
`
`
mysql -u root -p
`
### Creating migrations
`
dotnet ef migrations add InitialCreatedocker
`
### Removing migration
`
dotnet ef migrations remove
`
### Applying a migration to database
`
dotnet ef database update
`
### Drop a migration to database
`
dotnet ef database drop
`

### Bash Script for Automated Deployment (without migrate!!!)

```bash
#!/bin/bash
# Define your Git repository directory (one folder below the script location)
REPO_DIR="./PixelPrime"
DOCKER_BUILD_DIR="./Project/Project"
# Print debugging information
echo "Current Directory: $(pwd)"
echo "REPO_DIR: $REPO_DIR"
echo "DOCKER_BUILD_DIR: $DOCKER_BUILD_DIR"
# Step 1: Navigate to the repository and fetch updates
if [ -d "$REPO_DIR" ]; then
  cd "$REPO_DIR" || { echo "Failed to change directory to $REPO_DIR. Exiting."; exit 1; }
  echo "Fetching latest changes..."
  git fetch --all
else
  echo "Repository directory $REPO_DIR does not exist. Exiting."
  exit 1
fi
# Step 2: Stash any local changes
echo "Stashing any local changes..."
git stash
# Step 3: Find the newest branch with the prefix release/v{major.minor.patch}
echo "Checking out the latest release branch..."
# List branches matching the release/v pattern, sort by version, and checkout the newest one
NEWEST_RELEASE_BRANCH=$(git branch -r | grep 'origin/release/v[0-9]*\.[0-9]*\.[0-9]*' | sed 's/ *origin\///' | sort -Vr | head -n 1)
if [ -z "$NEWEST_RELEASE_BRANCH" ]; then
  echo "No release branch found."
  exit 1
else
  echo "Newest release branch is: $NEWEST_RELEASE_BRANCH"
  git checkout "$NEWEST_RELEASE_BRANCH" || { echo "Failed to checkout branch $NEWEST_RELEASE_BRANCH. Exiting."; exit 1; }
fi
# Apply the stashed changes if the branch switch was successful
if git stash list | grep -q 'stash@{0}'; then
  echo "Applying stashed changes..."
  git stash apply || { echo "Failed to apply stashed changes. Exiting."; exit 1; }
  # Delete all stashes after applying the stash successfully
  echo "Deleting old stashes..."
  git stash list | grep -v 'stash@{0}' | sed 's/.*: \(stash@{[0-9]*}\)/\1/' | xargs -r git stash drop
fi
echo "Switched to the latest release branch."
# Step 4: Navigate to the Docker build directory and run the Docker build command
if [ -d "$DOCKER_BUILD_DIR" ]; then
  cd "$DOCKER_BUILD_DIR" || { echo "Failed to change directory to $DOCKER_BUILD_DIR. Exiting."; exit 1; }
  echo "Running Docker build in $DOCKER_BUILD_DIR..."
  docker build -t my-aspnet-mvc-app . || { echo "Docker build failed. Exiting."; exit 1; }
  # Step 5: Run Docker Compose down and up -d
  echo "Bringing down any existing Docker Compose services..."
  docker compose down || { echo "Docker compose down failed. Exiting."; exit 1; }
  echo "Starting Docker Compose services in detached mode..."
  docker compose up -d || { echo "Docker compose up failed. Exiting."; exit 1; }
else
  echo "Docker build directory $DOCKER_BUILD_DIR does not exist. Exiting."
  exit 1
fi
echo "Version $NEWEST_RELEASE_BRANCH released successfully"