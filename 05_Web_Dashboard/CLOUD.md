# Run and deploy

## Local (VS Code)
Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder.

## GitHub Pages (free)
1. Push the whole project, including the hidden `.github` folder, to the `main` branch.
2. On GitHub: Settings > Pages > Source: GitHub Actions.
3. Run the workflow from the Actions tab. The site link appears there.

## Docker (runs on any cloud VM, for example AWS EC2)
    docker build -t zomato-dashboard .
    docker run -d -p 8080:80 zomato-dashboard
Open http://localhost:8080 (on EC2, use the public IP and allow port 8080).

## AWS S3 static website
    aws s3 mb s3://YOUR-UNIQUE-BUCKET
    aws s3 cp index.html s3://YOUR-UNIQUE-BUCKET/
    aws s3 cp data.js s3://YOUR-UNIQUE-BUCKET/
    aws s3 website s3://YOUR-UNIQUE-BUCKET --index-document index.html
Then, in the console, turn off Block Public Access for this bucket and add a bucket
policy allowing public `s3:GetObject`. The S3 website link is HTTP only.
Delete the bucket or VM when you finish, to avoid charges.
