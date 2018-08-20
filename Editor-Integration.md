* [Atom](https://github.com/JoshCheek/atom-seeing-is-believing) (the most polished and most likely to work without really needing to understand how things are wired together)
* [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=brandoncc.vscode-seeing-is-believing)
* [Sublime 2 and 3](https://github.com/JoshCheek/sublime-text-2-and-3-seeing-is-believing) (works reasonably, but isn't integrated with the package manager)
* [TextMate 1](https://github.com/JoshCheek/text_mate_1-seeing-is_believing)
* [TextMate 2](https://github.com/JoshCheek/text_mate_2-seeing-is_believing) (TM2 is actually looking really nice these days -- Josh Cheek, 18 Feb 2015)


Vim
---

These packages support SiB:

* [vim-seeing-is-believing](https://github.com/hwartig/vim-seeing-is-believing)
* [vim-ruby-xmpfilter](https://github.com/t9md/vim-ruby-xmpfilter)

Personally, I had difficulty with them, but [this](https://github.com/JoshCheek/dotfiles/blob/fda95cb9bff8d3caddea51402b64be8a82afeee9/vimrc#L131-L186) configuration has gotten me pretty far (note that I run vim from the command line, so it inherits my shell's environment variables). Also, that toggle command is bound to return, which is pretty aggressive, you might change that if it gets in your way.


Emacs Integration
-----------------

The unofficial integration is maintained by John Cinnamond [here](https://github.com/jcinnamond/seeing-is-believing). You can see him use it in [this](http://brightonruby.com/2016/the-point-of-objects-john-cinnamond/?utm_source=rubyweekly&utm_medium=email) presentation at 10 minutes.

Alternatively, adding this function to your Emacs configuration will get you pretty far:

```scheme
(defun seeing-is-believing ()
  "Replace the current region (or the whole buffer, if none) with the output
of seeing_is_believing."
  (interactive)
  (let ((beg (if (region-active-p) (region-beginning) (point-min)))
        (end (if (region-active-p) (region-end) (point-max)))
        (origin (point)))
    (shell-command-on-region beg end "seeing_is_believing" nil 'replace)
    (goto-char origin)))
```

It lets you call `seeing-is-believing` to replace the current region or current buffer contents with the output of running it through `seeing_is_believing`.