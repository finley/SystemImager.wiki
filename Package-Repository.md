## Add the repo to your system

Simple style -- just copy and paste, then execute this one-liner to install the repo config file:
<pre>
curl -s http://download.systemimager.org/install-repo.sh | sudo sh
</pre>

### Alternate Method 
Choose the appropriate chunk below, then scrape and paste the entire chunk at once.  No need to do one line at a time.

#### Ubuntu and Debian 
<pre>
# choose either the stable or testing repo
REPO=stable
REPOFILE=systemimager.org-$REPO.list
URL=http://download.systemimager.org/sources.list.d/$REPOFILE
sudo wget $URL -O /etc/apt/sources.list.d/$REPOFILE
wget http://download.systemimager.org/pub/brian@thefinleys.com.gpg.key -O - | sudo apt-key add -
</pre>

#### Red Hat, CentOS, and friends 
<pre>
# choose either the stable or testing repo
REPO=stable
REPOFILE=systemimager.org-${REPO}.repo
RELEASE=$(uname -r | sed -r -e 's/.*((el|fc)[0-9]+).*/\1/')
URL=http://download.systemimager.org/pub/yum.repos.d/$REPOFILE.$RELEASE
cd /etc/yum.repos.d/
curl --url $URL --output $REPOFILE
rpm --import http://download.systemimager.org/pub/brian@thefinleys.com.gpg.key 
</pre>    
   
### Browse the Repo ###
http://download.systemimager.org/pub/
