# Everybody Codes in Lua

Solutions for [Everybody Codes](https://everybody.codes), organized by year and language. **Don't commit inputs**, they're stored as `2026/inputs/<quest>/in<part>.txt` where part is a number.

Generate link to Topaz paste bin for longer code snippets:

```shell
$ paste-url 2026/lua/d1.lua
```

If it's short enough, do this:

```
$ cat code | sed 's/^/    /' | xsel -b
$ cat code | sed 's/^/    /' | pbcopy
```

Disable Copilot if necessary by adding `set exrc` to your Neovim configuration, then `echo 'let g:copilot_enabled=v:false' > .nvimrc`, open the file and `:trust` it.
