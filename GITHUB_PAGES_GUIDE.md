# Publish FruVera with GitHub Pages (free)

This is a static front-end preview. It can be hosted on GitHub Pages, but GitHub Pages does not run a backend, database, SMS OTP service, payment verification, or delivery integrations.

## 1. Create a GitHub repository
1. Sign in at https://github.com/ or create a free account.
2. Click **New repository**.
3. Name it `fruvera` (or another name you prefer).
4. Choose **Public** for the free GitHub Pages option on GitHub Free.
5. Select **Add a README file** if offered, then create the repository.

## 2. Upload the website files
1. Open the new repository.
2. Click **Add file → Upload files**.
3. Open this ZIP and upload the *contents* of the folder, not the outer folder itself.
4. Make sure `index.html`, `app.js`, `styles.css`, `.nojekyll`, and `README.md` are at the repository's top level.
5. Scroll down and click **Commit changes**.

## 3. Turn on GitHub Pages
1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**.
4. Click **Save**.
5. Wait for the deployment to finish. Open the **Actions** tab to check the Pages deployment if needed.
6. Your project-site address will normally be:
   `https://YOUR-GITHUB-USERNAME.github.io/fruvera/`

## 4. Update the site later
Edit a file in the repository or upload replacement files, then commit the changes. GitHub Pages republishes the site after the commit.

## Before taking real customer orders
The product catalogue and prices in this starter are examples. Replace them with verified products, prices, photos, ingredients, allergens, nutrition and legally required food/business information. The login, location, cart and checkout interactions are front-end demo behavior. Do not accept payment or promise a real order until a secure backend is connected for OTP, customer data, inventory, Razorpay order creation/signature verification, and delivery-provider serviceability/shipment tracking.

## Privacy reminder
A GitHub Pages website is publicly accessible. Do not upload API keys, passwords, customer data, OTP secrets, payment secrets, or private business documents to this repository.
