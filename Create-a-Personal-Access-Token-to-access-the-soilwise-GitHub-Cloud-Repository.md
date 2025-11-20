## Steps to Create a GitHub Personal Access Token (PAT) to access the GitHub Cloud Repository

To create an access token for ghcr.io (GitHub Container Registry), you'll need to create a GitHub Personal Access Token (PAT).

Images are stored under 'Packages'.

## Steps to Create a Token

1. **Go to GitHub Settings**
   - Click your profile picture in the top-right corner
   - Select "Settings"

2. **Navigate to Developer Settings**
   - Scroll down and click "Developer settings" in the left sidebar
   - Click "Personal access tokens"
   - Choose "Tokens (classic)" or "Fine-grained tokens"

3. **Generate New Token**
   - Click "Generate new token"
   - For **classic tokens**: Select the following scopes:
     - `write:packages` (includes read, write, and delete packages)
     - `read:packages` (if you only need to pull images)
     - `delete:packages` (if you need to delete packages)
     - `repo` (if your packages are in a private repository)
   
   - For **fine-grained tokens**: 
     - Set repository access
     - Under "Permissions", grant "Read and write" for "Packages"

4. **Generate and Copy**
   - Click "Generate token"
   - **Important**: Copy the token immediately—you won't be able to see it again

## Using the Token

**Login to ghcr.io:**
```bash
echo YOUR_TOKEN | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```

Or set it as an environment variable:
```bash
export CR_PAT=YOUR_TOKEN
echo $CR_PAT | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
```

That's it! You can now push and pull container images to/from ghcr.io.
