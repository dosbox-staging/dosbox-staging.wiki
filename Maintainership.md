# Maintenance and Release Notes

work-in-progress (rough notes right now)

contributing

steps
 - read style guide
 - read good-commit-message guide
 - read <insert some succinct effective c++14/17 references>
 - create a GitHub account
 - fork the project on GitHub
 - make a branch `<alias-initials>/<feature>-<ver>` -> `kc/add-ps1-audio-1`
 - 

changes
 - each commit should compile
 - each commit should cover one cohesive change
 - this approach ensures bugs can be isolated to a single commit using git-bisect
 
merging to master
 - one or more commits can form a PR
 - two reviewers (when possible)

syncing from upstream

```
 2102  git clone https://github.com/dosbox-staging/dosbox-staging
 2103  cd dosbox-staging/


 2104  git checkout svn/trunk
 2105  git reset --hard origin/svn/trunk
 2106  git checkout master
 2107  git checkout -b kc/merge-4459
 2108  git merge svn/trunk
 2109  git log -1 svn/trunk

 2158  git reset --hard 6d49e2b492cb2978ca8c4220d703d7537d1c6465
 2183  cd ./scripts/import-from-svn
 2201  gco po/better-import-script
 2184  ./svn-authors-prog.sh 
 2185  ll
 2186  cd ..
 2187  ll
 2188  cd ..
 2189  ll
 2190  /home/kcroft/import-from-svn/import-from-svn.sh 
 2191  gs
 2192  rm -rf dosbox-git-svn-4459/
 2193  /home/kcroft/import-from-svn/import-from-svn.sh 
 2194  find | grep auth
 2195  cd ./scripts/import-from-svn/
 2196  bash -x svn-authors-prog.sh 
 2197  cat svn-authors-prog.sh
 2198  ll
 2199  cp ~/import-from-svn/import-from-svn-new.sh 
 2200  gbla | grep import
 2202  ll
 2203  ./import-from-svn.sh 
 2204  git log
 2205  gs
 2206  cd ..
 2207  gs
 2208  ll
 2209  cd dosbox-git-svn-4459/
 2210  ll
 2211  find
 2212  cd ..
 2213  ll
 2214  pwd
 2215  ll
 2216  gl
 2217  ls
 2218  cd dosbox-git-svn-4459/
```

documentation
 - readme
 - build
 - packaging
 - github.io / changlog

release prep
 - CI weekly rollover (test and release within the week if good; or fix and start again next week!)
 - tagging
 - version strings in files
 - branching
 - create new project

release steps
 - release links in gitub.io
