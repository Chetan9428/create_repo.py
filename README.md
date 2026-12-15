import os

# Initialize Git repository
os.system("git init")

# Add GitHub repository URL
os.system("git remote add origin https://github.com/username/project.git")

# Add and commit changes
os.system("git add .")
os.system('git commit -m "Updated project files"')

# Push changes to GitHub
os.system("git push -u origin main")

# Pull latest changes from GitHub
os.system("git pull origin main")

# Check repository status
os.system("git status")

print("GitHub Push, Pull and Update Operations Completed!")

