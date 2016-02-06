Welcome to the dotfiles wiki!


# update git

```bash
# git version is old in centos, its like 1.7 so update
sudo yum -y remove git;
sudo yum -y install curl-devel expat-devel gettext-devel openssl-devel zlib-devel perl-ExtUtils-MakeMaker;
cd /tmp;
wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/git-core/git-1.9.0.tar.gz;
tar zxvf git-1.9.0.tar.gz;
cd git-1.9.0;
sudo ./configure --prefix=/usr/local;
sudo  make prefix=/usr/local all;
sudo  make prefix=/usr/local install;
git --version;
```
# install tig
```bash
cd /tmp;git clone http://github.com/jonas/tig;cd tig;make;make install;
```
# install vim
```bash
cd /tmp;git clone https://github.com/vim/vim.git;cd vim/src;./configure --prefix=$HOME/local;make;make install;