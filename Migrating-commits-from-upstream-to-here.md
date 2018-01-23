## Why?

Because we want to preserve the commit history of logic being moved from one repo to another.

## Instructions

This is what I did to get changes from Connexions/cnx-archive and Connexions/cnx-publishing:

1. Change directory to where you have cnx-db checked out:
   
   ```
   cd cnx-db
   ```
2. Clone cnx-archive inside cnx-db:
   
   ```
   git clone git@github.com:Connexions/cnx-archive.git
   cd cnx-archive
   git remote rm origin  # so we don't accidentally push our changes to github
   ```
3. Filter out all the files except the sql directory:
   
   ```
   git filter-branch --subdirectory-filter cnxarchive/sql/ -- --all HEAD
   ```
4. Create the cnx-db directory structure within cnx-archive:
   
   ```
   mkdir -p cnxdb/migrations cnxdb/archive-sql
   touch cnxdb/migrations/.gitkeep cnxdb/archive-sql/.gitkeep
   git add cnxdb/migrations cnxdb/archive-sql
   git commit -a -m 'Add cnxdb directory structure'
   ```
5. Move the "Add cnxdb directory structure" commit to before the commits you want to cherry pick, for example:
   
   ```
   git rebase -i 49c510b^
   ```
6. Move files in the commits to the new cnxdb directories:
   
   ```
   git filter-branch -f --tree-filter 'test -d cnxdb/migrations && mv migrations/* cnxdb/migrations; test -d cnxdb/archive-sql && mv * cnxdb/archive-sql || echo -n' HEAD
   ```
7. Go back to cnx-db and add cnx-archive as a remote:
   
   ```
   cd ..
   git remote add cnxarchive ./cnx-archive
   git remote update -p
   ```
8. Cherry pick the commits you want into cnx-db:
   
   ```
   git cherry-pick 49c510b^..cnxarchive/master
   ```
