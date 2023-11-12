## Repository

```yaml
repository:
  - name: reaper # the name of this task
    url: github.com/leslieleung/reaper # the url of the repository
    cron: "0 * * * *" # only works in daemon mode
    storage: # storages defined in the storage part of the config
      - localFile
      - backblaze
    useCache: True # if enabled, REAPER would keep the cloned repository and use git pull on next run
```

## Storage

```yaml
storage:
  - name: localFile
    type: file
    path: ./repo
  - name: backblaze
    type: s3
    endpoint: s3.us-west-000.backblazeb2.com
    region: us-west-000
    bucket: your-bucket-name
    accessKeyID: your-access-key-id
    secretAccessKey: your-secret-access-key
```