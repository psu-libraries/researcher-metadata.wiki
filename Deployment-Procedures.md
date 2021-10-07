When you're ready to deploy a branch or commit, run use Capistrano.

## Check Connection

Ensure that you can ssh into the server with our deploy user

    ssh -p 1855 -l deploy rmdweb1qa.vmhost.psu.edu

## Package Gems

All required gems are stored in `vendor/cache`. To ensure the cache is up-to-date, run:

    bundle package

Commit any added gems to the repo.

## Deploy

Run the relevant cap command and enter the name of the tag, commit, or branch you wish to deploy.

### QA

    bundle exec cap qa deploy

### Staging

    bundle exec cap staging deploy

### Production

    bundle exec cap production deploy

## Updating Gem Cache

Deployments may fail if the x86_64 versions of certain gems are not in `vendor/cache`. If you see errors to the effect that a particular gem was not found, either re-run `bundle package` or download the platform-specific gem. For example:

    gem fetch libv8-node -v '15.14.0.1' --platform x86_64-linux
    mv libv8-node-15.14.0.1-x86_64-linux.gem vendor/cache

This downloads `libv8-node-15.14.0.1-x86_64-linux.gem` and moves it into the cache. Commit, push, and then re-run cap deploy. 
    
