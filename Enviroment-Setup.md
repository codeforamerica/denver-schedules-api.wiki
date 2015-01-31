# Git
This project is cross-platform. To avoid noisy commits from changes to line-endings, set autocrlf to true. 
```
git config core.autocrlf true
```

When adding files, you may see the following: **warning: LF will be replaced by CRLF in .travis.yml. The file will have its original line endings in your working directory.** It's throwing out your line endings in favor of the standard CRLF ones. It can be ignored.

# Mac OS/Linus
**IDE**: Use [Xamarin Studio] [xamarin]

```bundle install Gemfile```

[xamarin]: http://xamarin.com/download

# Windows
**IDE**: Use [Visual Studio Express] [express]
```bundle install Gemfile```

## Testing 
* Tools > Extension and Updates > Online > Nunit Test Adapter
* Restart Visual Studio

[express]: http://www.microsoft.com/en-us/download/details.aspx?id=34673