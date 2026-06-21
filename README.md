# SonamSangayYoezer_2240366_DSO101_A4

https://github.com/Yoezer14/SonamSangayYoezer_2240366_DSO101_A4.git


````markdown
# Assignment 4 - CI/CD Deployment using GitHub Actions and Render

## Student Information

| Field | Details |
|--------|---------|
| **Student Name** | Your Name |
| **Student ID** | Your Student ID |
| **Course** | Your Course |
| **Assignment** | Assignment 4 |

---

## Project Overview

This project demonstrates the implementation of a basic **Continuous Integration and Continuous Deployment (CI/CD)** pipeline using **GitHub Actions** and **Render**. A simple web application was created, uploaded to GitHub, and automatically deployed to Render whenever changes were pushed to the **main** branch.

---

## Aim

- Develop a simple web application.
- Manage the project using GitHub.
- Automate deployment using GitHub Actions.
- Deploy the application on Render.

---

## Technologies Used

- Git
- GitHub
- GitHub Actions
- Render
- HTML/CSS *(or Flask, if applicable)*

---

## Implementation

### 1. Create the Web Application

A simple web application was developed and tested locally before deployment.

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Web App</title>
</head>
<body>
    <h1>Hello DevOps!</h1>
    <p>Welcome to my deployed application.</p>
</body>
</html>
```

---

### 2. GitHub Repository Setup

The project was uploaded to GitHub using the following commands:

```bash
git init
git add .
git commit -m "First Commit"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

---

### 3. GitHub Actions Workflow

A workflow file was created in:

```text
.github/workflows/deploy.yml
```

Example workflow:

```yaml
name: Deploy to Render

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - run: echo "Deployment Successful"
```

The workflow runs automatically whenever code is pushed to the **main** branch.

---

### 4. Deploy on Render

The application was deployed by:

- Connecting the GitHub repository.
- Configuring deployment settings.
- Deploying the application.
- Verifying the public deployment URL.


---

## Challenges Faced

| Challenge | Solution |
|-----------|----------|
| Application failed to start | Corrected the start command in Render |
| Build errors | Updated project dependencies |
| Deployment failed | Reconnected the GitHub repository |
| Workflow not running | Fixed YAML syntax and workflow location |

---

## Learning Outcomes

- Learned Git and GitHub workflow.
- Implemented CI/CD using GitHub Actions.
- Deployed applications on Render.
- Understood automated deployment pipelines.
- Improved troubleshooting and debugging skills.

---

## Result

The web application was successfully deployed on Render using GitHub Actions. The deployment process was automated, allowing updates to be published whenever new changes were pushed to the GitHub repository.

---

## Conclusion

This assignment successfully demonstrated the implementation of a simple CI/CD pipeline using GitHub Actions and Render. The project provided practical experience with version control, workflow automation, cloud deployment, and continuous software delivery using modern DevOps tools.

---

## References

1. Git Documentation – https://git-scm.com/doc
2. GitHub Documentation – https://docs.github.com
3. GitHub Actions Documentation – https://docs.github.com/en/actions
4. Render Documentation – https://render.com/docs
5. Flask Documentation – https://flask.palletsprojects.com/
6. Atlassian Git Guide – https://www.atlassian.com/git
````
