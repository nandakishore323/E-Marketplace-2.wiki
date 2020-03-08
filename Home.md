**# Installation Guide**

# Repository cloning:
```bash
git clone https://<your_username>@git.iris.nitk.ac.in/IRIS-NITK/IRIS.git
```
Example:
```bash
git clone https://akshayrevankar@git.iris.nitk.ac.in/IRIS-NITK/IRIS.git
```

# Ruby setup
## Ruby Version Manager (RVM) :
The ruby environment has been setup on the system using RVM as it gives us greater flexibility to use different versions of Ruby and install/remove gems [1] without breaking already installed packages.

You can install RVM using:

```bash
curl -sSL https://rvm.io/mpapis.asc | gpg --import -
\curl -sSL https://get.rvm.io | bash -s stable
```

## Rails :
The application had begun with a rails build of Rails 4.0 on Ruby 2.0. The newer version of Rails 4.2 was not back-compatible with Rails 4.0 and was not ported for a long time. The application had been ported to the latest Rails 5.0.0 (due to the back-compatibility added) running on Ruby 2.3.2. Currently, the application uses Rails 5.2.2 running on Ruby 2.6.1

You can install Ruby 2.6.1 using :

```bash
rvm install 2.6.1
rvm use 2.6.1 --default
```

Bundler package for installation through Gemfile

```bash
gem install bundler
gem install rails -v 5.2.2
```

To install few JS gems, you need NodeJS installed on your system:
`sudo apt install nodejs`

To install the RMagick gem, install the following in your system:

```bash
sudo apt-get install imagemagick libmagickcore-dev libmagickwand-dev
```
