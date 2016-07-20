installation
============

## prerequisite
  * install ruby 2.1
```bash
sudo apt-get install python-software-properties
sudo apt-add-repository ppa:brightbox/ruby-ng
sudo apt-get update
sudo apt-get install ruby2.1 ruby2.1-dev ruby-switch
sudo ruby-switch --set ruby2.1
```

## jekyll
  * install
```bash
gem install jekyll
```

  * start
```bash
jekyll new test-site
cd test-site
jekyll serve
```
=> http://localhost:4000

## references
  * basic
[jekyllrb-ko](http://jekyllrb-ko.github.io/)
  * jekyll with github pages
[github-jekyll](https://nolboo.github.io/blog/2013/10/15/free-blog-with-github-jekyll/)
  * themes
[jekyllthemes](http://jekyllthemes.org/)
