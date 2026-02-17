# Deploying Your Streamlit App

This guide walks you through deploying your Insurance Premium Prediction app to Streamlit Community Cloud.

## Prerequisites

1.  **GitHub Account**: You need a GitHub account. If you don't have one, sign up at [github.com](https://github.com/).
2.  **Streamlit Account**: You need a Streamlit account connected to your GitHub. Sign up at [share.streamlit.io](https://share.streamlit.io/).

## Step 1: Prepare Your Project for GitHub

1.  **Verify Files**: Ensure `requirements.txt` and `app/` (containing `main.py`, `prediction_helper.py`, and `artifacts/`) are in your project folder.
2.  **Initialize Git (if not already done)**:
    Open your terminal in the project root (`c:\Users\Shyam\PycharmProjects\CodeBasicsProj1\Insurance-Premeium-Prediction`) and run:
    ```bash
    git init
    git add .
    git commit -m "Initial commit for Streamlit deployment"
    ```
    *(Note: You might want to create a `.gitignore` file to exclude virtual environments like `.venv` or `.idea` folders before committing. See Step 4 if you haven't.)*

## Step 2: Push to GitHub

1.  **Create a New Repository**: Go to GitHub and create a new **public** repository (e.g., `insurance-premium-prediction`).
2.  **Push Code**: Follow the instructions on GitHub to push your existing code to the new repository.
    ```bash
    git remote add origin https://github.com/YOUR_USERNAME/insurance-premium-prediction.git
    git branch -M main
    git push -u origin main
    ```

## Step 3: Deploy on Streamlit Cloud

1.  **Log in to Streamlit Cloud**: Go to [share.streamlit.io](https://share.streamlit.io/).
2.  **New App**: Click the "New app" button.
3.  **Select Repository**:
    *   **Repository**: Choose your `insurance-premium-prediction` repo.
    *   **Branch**: `main` (or `master`).
    *   **Main file path**: `app/main.py`. **Important**: Since your `main.py` is inside the `app` folder, you must specify `app/main.py`.
4.  **Deploy**: Click "Deploy!".

## Step 4: (Optional) Create a `.gitignore`

To avoid uploading unnecessary files to GitHub, create a file named `.gitignore` in your project root with the following content:

```text
.venv
.idea
__pycache__
*.pyc
.DS_Store
```

## Troubleshooting

-   **ModuleNotFoundError**: If you see an error like "Module not found: xgboost", check your `requirements.txt` to ensure the package is listed.
-   **FileNotFoundError**: If the app can't find `artifacts/model_rest.joblib`, ensure the `artifacts` folder was committed and pushed to GitHub. The recent code change in `prediction_helper.py` handles path resolution relative to the script location, which is robust for deployment.
