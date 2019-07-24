## Add the repo to your system

Simple style -- just copy, paste, and execute this one-liner to install the repo config file:
<pre>
curl -s http://download.systemimager.org/install-repo.sh | sudo sh
</pre>

### Alternate Method 
Choose the appropriate chunk below, then scrape and paste the entire chunk at once.  No need to do one line at a time.

#### Ubuntu and Debian 
<pre>
REPO=stable
REPOFILE=systemimager.org-$REPO.list
TARGET=/etc/apt/sources.list.d/$REPOFILE

echo "deb https://dl.bintray.com/systemimager/debian stable main"       >  $TARGET
echo "# deb-src https://dl.bintray.com/systemimager/debian stable main" >> $TARGET

wget http://download.systemimager.org/pub/brian@thefinleys.com.gpg.key -O - | sudo apt-key add -
</pre>

#### Red Hat, CentOS, and friends 
<pre>
REPO=stable
REPOFILE=systemimager.org-${REPO}.repo
OS_RELEASE=$(rpm -q rpm | sed -r -e 's/.*((el|fc)[0-9]+).*/\1/')
TARGET=/etc/yum.repos.d/$REPOFILE

echo "[systemimager-${REPO}]"       >  $TARGET
echo "name=SystemImager (${REPO})"  >> $TARGET
echo "baseurl=https://dl.bintray.com/systemimager/rpms/${OS_RELEASE}/\$basearch/" >> $TARGET
echo "gpgcheck=0"                   >> $TARGET
echo "enabled=1"                    >> $TARGET

rpm --import http://download.systemimager.org/pub/brian@thefinleys.com.gpg.key
</pre>    
   
### Browse the Repo ###
https://bintray.com/systemimager
