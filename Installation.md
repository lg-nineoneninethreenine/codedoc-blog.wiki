# Prerequisites
1. NodeJS
2. Git
3. VS Code (or editor of choice)

# Steps:

1. Run `npm i -g @codedoc/cli` on CMD or Terminal
2. Clone your codedoc repo (or) run `codedoc init` to initialise the CODEDOC website
3. Edit via VSCode
4. If you want it deployed on Netlify or Vercel:
    1. run `codedoc build`
    2. Move the `dist` folder and deploy
5. If you want it on coding.blog or GitHub Pages:
    1. Make an empty repo
    2. Initialise repo locally and connect origin to GitHub.
    3. Commit and push
    4. Deploy to GH Pages by going to [`CONNECT-platform/coding.blog`](https://github.com/CONNECT-platform/coding-blog), going to `.github/workflows`, and copying the entire content in `deploy-to-gh-pages.yml` to your own workflow and making a push. Then, it is deployed.
6. Deploying to coding.blog: 
    1. Getting Git URL(looks like `https://github.com/username/repo.git`)
    2. Get a domain from coding.blog and ask @loreanvictor for permission to sanction.
    Steps:
        1. Go to [`coding.blog`](https://coding.blog)
        2. Search for `Prospective Creators`
        3. Put a domain and email. Eg: email: youremail@domain.com;
                                       Domain: choice.coding.blog
          Replace `choice` with your choice.
        4. Ask @loreanvictor by making an issue in `coding-blog` repo.
        5. Get sanctioned
        6. Follow the steps.
    3. Put Git URL in Git URL section
    4. Hit the `Publish` button and wait for email.

# Voila!