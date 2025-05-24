## On local

```
bin/rails credentials:edit
bin/rails credentials:edit -e development
bin/rails credentials:edit -e staging
bin/rails credentials:edit -e production
```
Add following to `.gitignore`:

```
/config/credentials/development.yml.enc
/config/credentials/*.key
```
Only commit
```
.gitignore
credentials.yml.enc
staging.yml.enc
production.yml.enc
```
to Git.

## On Render
Copy `production.key` to `RAILS_MASTER_KEY` and deploy.

![image](https://github.com/user-attachments/assets/d9600830-6398-4229-b728-090bf799db95)
