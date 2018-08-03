= Wiki Management =
This whole wiki config is not invent by myself, actually, I learned it from 'Manuel Dewald'. You 
can find the original post here: "https://opensource.com/article/18/6/vimwiki-gitlab-notes". I
change a little bit, the original pos using gitlab as the repository server, which I'm using 
github. No big difference.
== Auto update note on save(:w) ==
You need to install an additional vim plugin and insert following code to your vimrc
```vim
:cd %:p:h
silent! !git pull > /dev/null
:e!
autocmd! BufWritePost * silent! !git add .;git commit -m "vim autocommit" > /dev/null; git push > /dev/null&
```
