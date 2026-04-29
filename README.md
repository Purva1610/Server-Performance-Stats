GitHub Pages Deployment Workflow

This project demonstrates a automated CI/CD pipeline using GitHub Actions. It is configured to automatically deploy a static website to GitHub Pages whenever changes are made specifically to the `index.html` file.

 🚀 Live Demo
You can view the deployed site here: 
https://github.com/Purva1610/GitHub_Pages_Deployment.git

Project URL
https://roadmap.sh/projects/github-actions-deployment-workflow

 🛠 Project Structure
- `index.html`: The main landing page of the website.
- `.github/workflows/deploy.yml`: The GitHub Actions configuration file.
- `README.md`: Project documentation.

 ⚙️ How It Works
The workflow in this repository is designed with a path filter. It will only trigger a deployment if a commit contains changes to the `index.html` file. 

Workflow logic:
1. Trigger: Push to `main` branch.
2. Filter: Check if `index.html` was modified.
3. Build: Check out the code.
4. Deploy: Upload the file to GitHub's hosting servers.

 📝 Setup Instructions
1. Clone the repository.
2. Ensure GitHub Actions is selected as the source in your repository's Settings > Pages menu.
3. Modify `index.html` and push your changes to see the automation in action!
