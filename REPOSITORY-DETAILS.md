# GitHub repository details

Display name: **InboxLens — Message Classification Lab**

Suggested repository name: `inboxlens-message-lab`

Description (paste in About):

A browser-based SMS spam-classification lab using TF-IDF and Naive Bayes, with token explanations and evaluation after message deduplication.

Topics (enter separately):

`natural-language-processing spam-classification sms-classification tf-idf naive-bayes scikit-learn javascript`

Website: paste your actual Vercel deployment URL after deploying. A suggested slug is not a reserved or deployed domain.

In About, keep Deployments enabled. Show Releases or Packages only if you use those features.

## Rename after pushing

In the existing GitHub repository, open Settings → General → Repository name. Enter `inboxlens-message-lab` and choose Rename. Then, inside your local Git clone:

```powershell
git remote set-url origin https://github.com/SOLANKYYY/inboxlens-message-lab.git
python scripts/update_repo_links.py inboxlens-message-lab
python scripts/build_standalone.py
git add .
git commit -m "Update repository links after rename"
git push
```

Update the connected repository in Vercel if necessary and check the live Source link. This package has not changed your remote repository.
