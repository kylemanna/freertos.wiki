# Notes on How to Create Mirror

    git svn clone -t tags -b branches -T trunk  http://svn.code.sf.net/p/freertos/code freertos
    cd freertos
    git remote add github git@github.com:kylemanna/freertos.git
    git for-each-ref --format="%(refname:short) %(objectname)" refs/remotes/origin/tags |  cut -d / -f 3- | \
        while read ref \
        do \
            t=${ref%% *}; h=${ref#* }; git tag -a $t $h -m 'import tag from svn' \
        done
    git tag -l 
    git push github --tags