GitHub Profile Analyzer & Developer Insights
🚀 Overview
This tool provides a comprehensive analysis of a GitHub user's profile and public repository data. It fetches real-time data using the GitHub API to generate performance scores, technical stack visualizations, and professional PDF reports.

✨ Features
Profile Scoring: Calculates a score (0-100) based on repository count, star impact, and profile completeness.
Language Analysis: Visualizes the primary programming languages used across projects.
Impact Metrics: Tracks total stars, forks, and repository growth over time.
Interactive Visualizations: Uses Plotly for dynamic charts showing repository timelines and popularity.
Professional Export: Generates a downloadable PDF report and a CSV dataset of the user's repositories.
🔑 Setup
To avoid GitHub API rate limits (60 requests per hour for unauthenticated users vs. 5,000 for authenticated users):

Generate a Personal Access Token (classic) on GitHub (under Settings > Developer Settings).
In this Colab notebook, click the Secrets (key icon) on the left sidebar.
Add a new secret named GITHUB_TOKEN and paste your token as the value.
Enable notebook access for the secret.
🛠️ Usage
Run the initialization cells to import libraries and define the GitHubAnalyzer class.
Enter a GitHub username or a full profile URL when prompted.
Review the generated charts and metrics.
Download the professional PDF report generated at the end of the notebook.
