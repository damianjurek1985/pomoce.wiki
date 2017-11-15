# **GoogleChromes**

1.sudo apt-get install libxss1 libappindicator1 libindicator7

2.wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

3.sudo dpkg -i google-chrome*.deb

4.sudo apt-get install -f

#**Chrome hendlessly**

1.sudo apt-get install xv

#**Chromedriver**

1.sudo apt-get install unzip

2.wget -N http://chromedriver.storage.googleapis.com/2.26/chromedriver_linux64.zip

3.unzip chromedriver_linux64.zip

4.chmod +x chromedriver

5.sudo mv -f chromedriver /usr/local/share/chromedriver

6.sudo ln -s /usr/local/share/chromedriver /usr/local/bin/chromedriver

7.sudo ln -s /usr/local/share/chromedriver /usr/bin/chromedriver
