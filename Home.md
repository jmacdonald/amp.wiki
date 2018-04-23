Share [textmate themes, and sublime text syntaxes](https://amp.rs/docs/configuration/) that work well with amp.

### Themes

* [base16-eighties](https://raw.githubusercontent.com/chriskempson/base16-textmate/master/Themes/base16-eighties.tmTheme)

### Syntaxes

* [Shell Script (Bash)](https://raw.githubusercontent.com/jesselucas/dotfiles/master/amp/syntaxes/Shell-Unix-Generic.sublime-syntax)
* [graphQL IDL](https://raw.githubusercontent.com/dncrews/GraphQL-SublimeText3/master/GraphQL.sublime-syntax)

### Example Installation

    [[ `uname` -eq "Darwin" ]] && cd ~/Library/Application\ Support/amp/themes || cd ~/.config/amp/themes
    curl -OL https://raw.githubusercontent.com/chriskempson/base16-textmate/master/Themes/base16-eighties.tmTheme
  
    [[ `uname` -eq "Darwin" ]] && cd ~/Library/Application\ Support/amp/syntaxes || cd ~/.config/amp/syntaxtes
    curl -OL https://raw.githubusercontent.com/dncrews/GraphQL-SublimeText3/master/GraphQL.sublime-syntax
