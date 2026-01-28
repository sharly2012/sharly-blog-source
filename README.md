### create or user old project
```shell
npm install -g hexo-cli
hexo init my-blog
cd my-blog
npm install
```

### local run 
```shell
hexo clean
hexo g
hexo s
```
### deploy server
```shell
hexo clean
hexo g
hexo d
```

### add a new article & publish
```shell
hexo new post "new_article"
# create a new article under source/_posts/new_article.md
# edit new_article.md，if done execute the shell underlines
hexo clean
hexo g
hexo d
```