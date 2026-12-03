YOUSSEF SHERIF PORTFOLIO - GITHUB PAGES STEPS (Windows cmd)

You do every step yourself. Nothing is pushed for you.

STEP 1. Unpack the site
Open cmd in the folder that has unpack.dart and the downloaded text file, then run:
    dart run unpack.dart portfolio_site_final.txt .
(Type the exact downloaded file name, including .txt.)
This creates the folder "portfolio" with index.html inside it.

STEP 2. Add your CV
Copy your CV PDF into the portfolio folder and name it exactly:
    Youssef_Sherif_CV.pdf
So the folder contains index.html and Youssef_Sherif_CV.pdf side by side.

STEP 3. Check it locally
    cd portfolio
    start index.html
Scroll through the whole page and click the CV button.

STEP 4. Create the GitHub repository
Open https://github.com/new and create a PUBLIC repository named exactly:
    Youssefsherif0070.github.io
Leave "Add a README" unchecked. Click Create repository.
(If this repository already exists, skip this step.)

STEP 5. Upload the site
Still inside the portfolio folder in cmd:
    git init
    git add .
    git commit -m "Portfolio site"
    git branch -M main
    git remote add origin https://github.com/Youssefsherif0070/Youssefsherif0070.github.io.git
    git push -u origin main
If git asks you to sign in, use your GitHub account in the window that opens.

STEP 6. Turn on GitHub Pages
On GitHub open the repository, then Settings, then Pages.
Under "Build and deployment" set Source to "Deploy from a branch".
Set Branch to "main" and folder to "/ (root)", then click Save.

STEP 7. Open the site
After 1 to 2 minutes your site is live at:
    https://youssefsherif0070.github.io/
Use this link on your CV, LinkedIn and GitHub profile.

TO UPDATE LATER (inside the portfolio folder):
    git add .
    git commit -m "Update"
    git push
