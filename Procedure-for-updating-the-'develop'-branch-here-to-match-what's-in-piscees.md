* update your remote tracking branches

    git fetch --all -p -v

* check out your local branch called develop.

    git checkout develop

* make your local branch look identical to piscees/develop

    git reset --hard piscees/develop

    NOTE: This is a potentially destructive command - it will throw away any
    local commits on develop that are not on piscees/develop AND any local
    working copy changes. However, since we aren't supposed to be working
    directly on develop ever, this shouldn't be a problem. But it's always good
    to stop and make sure things are what you think they are before doing a hard
    reset.

* now that your local develop is up-to-date, push it over to cesm to update develop there

    git push cesm develop <-- I am assuming here that your remote for the CISM
    repo in your CESM org is called 'cesm'
