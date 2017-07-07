#### Xcode

You will need to install Xcode from the app store. Apple's Command Line Tools is not enough for some of the node modules that we use. Make sure to open Xcode before you clone any MM repo in SourceTree.

#### git
Implement these git tips: https://github.com/machinemetrics/Dashboard/wiki/git-tips
It will be best if you can do that before cloning any repos, especially the post-commit
hook that keeps you from committing to master directly (which you don't want to do).

#### brew packages
Install [brew](http://brew.sh/)

- `brew install git`
- `brew install python` (python 2.7)
- `brew install ag` (suggested. aka the silver searcher; a better grep.)
- `brew install awscli`
- `brew install vim`
- `brew install bash`
- `brew install jq`
```bash
sudo bash -c "echo /usr/local/bin/bash >> /etc/shells"
```

Don't install these.
Use docker instead!  https://github.com/machinemetrics/Dashboard/wiki/Docker
Still need command-line tools, but probably get those other ways.
See:
- `# NO brew install memcached`
- `# NO brew install redis`
- `# NO brew install mysql`
- `# NO brew install postgresql`

Casks:
- `brew cask install iterm2`
- `brew cask install google-chrome`
- `brew cask install postman`
- `brew cask install mysqlworkbench`
- `brew cask install pgadmin4`
- `brew cask install webstorm`
- `brew cask install slack`
- `brew cask install docker`
- `brew cask install rdm`

[ Note that you may be better off installing the Postman Chrome app than using brew cask to install it. Postman Interceptor (used to share cookies between Postman and Chrome does not seem to work with the native application. ]

### db cmdline tools
```bash
echo export PATH='$PATH':"'/Applications/pgAdmin 4.app/Contents/SharedSupport'" >> ~/.profile
echo export PATH='$PATH':"'/Applications/MySQLWorkbench.app/Contents/MacOS'" >> ~/.profile
```

#### starting services
Here's how you can start services on OS X:

But, no, you're using Docker, right?  Do the docker thing.
```
brew services start redis
brew services start mysql
brew services start postgresql
brew services start memcached
```

The docker thing is:
```
docker start redis postgres mysql memcached
```



#### AWS CLI
[awscli](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)

set up these 2 files, and add a line to your `~/.profile`:

```bash
mkdir ~/.aws
chmod 600 ~/.aws
echo [default] > ~/.aws/config
echo region = us-west-2 >> ~/.aws/config
echo [default] > ~/.aws/credentials
echo aws_access_key_id = **acquire-safely** >> ~/.aws/credentials
echo aws_secret_access_key = **acquire-safely** >> ~/.aws/credentials
echo export AWS_REGION=us-west-2 >> ~/.profile
```

### NodeJS

We're using Node 6.10 everywhere now.

### MS Office
You might want Excel.
Here's a private message that explains how to do it:
https://machinemetrics.slack.com/archives/D1JE19LLW/p1475764950000002
The above link will only be useful if you're Trevor or Jacob.  Ask one of them for help if you want MS Office.

#### .profile
Run this:
```bash
echo ". ~/Code/Dashboard/scripts/mm_profile" >> ~/.profile
```

Peruse it briefly to see what goodies it has for you.

