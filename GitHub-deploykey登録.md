https://qiita.com/tamorieeeen/items/c24f8285448b607b12dd

id_rsa_githubを登録  
chmod 600 ~/.ssh/id_rsa_github

```
Host github.com
  HostName github.com
  IdentityFile ~/.ssh/id_rsa_github
  User git
```
chmod 600 ~/.ssh/config


--- 
git remote add origin URL
