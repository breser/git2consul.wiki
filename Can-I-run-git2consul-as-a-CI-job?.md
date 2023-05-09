## The basics:

setup:
run `git2consul` in a context that has been initiated with:
```
npm i -g git2consul pino-pretty
```

When you provide a single repo, and do not include any hooks - the process runs, and exits once the repo is udpated.

e.g:
```
{
  "local_store": "/var/git2consul/.cache",
  "logger" : {
    "name" : "git2consul",
    "streams" : [{
      "level": "info",
      "stream": "process.stdout"
    }]
  },
 "repos" : [{
    "name" : "main",
    "url": "https://github.com/ryanbreen/git2consul_data.git",
    "branches": ["master"]
   }]
}
```
## in Jenkins
TBD

## in github actions
TBD

## in gitlab-CI

**NOTES:**
1.  would have been better if it did not need to checkout the repo, but use the repo found already checked out by gitlab. If anybody finds how to do that - update this page.
2. If your repo is private - you need to add creds as part of the URL or using similar technique

Assume this project structure:
```
+ consul-data (directory, with all the git2consul keys)
+ .gitlab-ci.yaml (file)
+ git2consul.template.json
```

**.gitlab-ci.yaml**:


```yaml
stages: [ setup ]

setup:
  image: node:lts
  stage: git2consul
  variables:
    CONSUL_ENDPOINT: localhost
    CONSUL_PORT: 8500
    TOKEN: $CONSUL_TOKEN  #provided securely from hosted CI variables
  script:
    - npm i -g git2consul pino-pretty
    - sed "s/@REPO@/$CI_REPOSITORY_URL/" git2consul.template.json > git2consul.json
    - git2consul --config-file git2consul.json | pino-pretty --ignore v
  cache:
    paths: 
     - .git2consul-cache
```

**git2consul.template.json**:
```json
{
  "local_store": ".git2consul-cache",
  "logger" : {
    "name" : "git2consul",
    "streams" : [{
      "level": "info",
      "stream": "process.stdout"
    }]
  },
 "repos" : [{
    "name" : "main",
    "url": "@REPO@",
    "branches": ["master"],
    "source_root: "consul-data"
   }]
}
```