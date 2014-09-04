You can easily enable lolcommits across all your local Git repos (and any repos you may clone or add in the future). Use `git init` and the `init.templatedir` setting to achieve this, like so;

    # after enabling lolcommits for a repo (explained above)
    # create a template dir for hooks (if you don't already have one)
    mkdir -p ~/.git_template/hooks

    # tell git to use this template dir (globally)
    git config --global init.templatedir '~/.git_template'

    # copy the post-commit hook from any lolcommits enabled repo
    cp [path/to/lolcommit-enabled-repo]/.git/hooks/post-commit ~/.git_template/hooks/

    # navigate to all existing local repos on your machine and type
    git init

The template and post-commit hook will be applied to existing repos (and any newly cloned or initialized repos). For more information on `git init` and the `init.templatedir` setting take a look at the [Git docs](http://www.git-scm.com/docs/git-init).

We prefer to use the existing template mechanism in Git to do this, rather than bake some extra command for these steps into the lolcommits gem.