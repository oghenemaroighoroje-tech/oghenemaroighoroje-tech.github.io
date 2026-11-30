# Oghenemaro Ighoroje — Static DevOps Portfolio

Responsive static portfolio built with plain HTML, CSS and JavaScript. No build tools, framework, database or backend are required.

## Preview
Open `index.html` in a browser, or run `python3 -m http.server 8000` from this directory and visit `http://localhost:8000`.

## Deploy on AWS
Recommended production architecture: **private S3 bucket + CloudFront + Origin Access Control (OAC)**.
1. Create an S3 bucket and keep Block Public Access enabled.
2. Upload the contents of this directory to the bucket root.
3. Create a CloudFront distribution with the S3 bucket as origin and configure Origin Access Control.
4. Set the CloudFront default root object to `index.html`.
5. For a custom domain, request/validate an ACM certificate in `us-east-1`, attach it to CloudFront, and point DNS to the distribution.

For a quick non-production test, S3 static website hosting can be enabled, but CloudFront with a private bucket is preferred for production.

## Before publishing
- Verify that all resume metrics and claims are approved for public display.
- Add detailed case studies, architecture diagrams and GitHub links for projects you can publicly demonstrate. The current project cards are framed as project areas from the resume, not as links to published repositories.
- Add a downloadable PDF resume and credential verification links if desired.
- Review the contact details and LinkedIn URL.


## Your portrait and certificate gallery
Your supplied professional portrait is included at `assets/profile.png`.

The certification section displays six image cards. Add your genuine certificate scans or screenshots using these filenames:
- `assets/certifications/aws-solutions-architect-professional.jpg`
- `assets/certifications/aws-solutions-architect-associate.jpg`
- `assets/certifications/aws-cloud-practitioner.jpg`
- `assets/certifications/kubernetes-lfs158.jpg`
- `assets/certifications/api-penetration-testing.jpg`
- `assets/certifications/api-security-fundamentals.jpg`

JPG and PNG images work. If an image is not present, a clearly marked placeholder appears. Replace the placeholders with your actual certificates before publishing. Upload the entire `assets` folder to GitHub Pages along with the HTML, CSS and JavaScript files.


## Certificate images included
All six certificate images supplied for this portfolio are included in `assets/certifications/`. Select a certificate preview on the website to open its full-size image. Upload the complete `assets` folder when publishing to GitHub Pages or AWS.


The six supplied certificate image files are already included and displayed in the Certifications gallery. Each image is shown at a larger size with its full artwork visible; clicking it opens the original image in a new tab.
