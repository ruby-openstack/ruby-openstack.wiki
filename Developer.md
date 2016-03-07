# Development environment
To work on OpenStack, you need access to a OpenStack cluster. This is not an easy task because the setup is sort of complicated. Luckily, OpenStack privide a handy toolbox to install a complete cluster on a single virtual machine (called DevStack). To install this, read along.

Install [VirtualBox](https://www.virtualbox.org/) and set up a simple [Ubuntu 14.04 Server](http://releases.ubuntu.com/14.04/) VM (mount the Image as CD and follow the installation routine). To make your life a little easier, install openssh and connect to the VM.

Install the needed tools
```
apt-get install -y build-essential linux-headers-generic linux-headers-$(uname -r)
apt-get install -y git vim
```

Next, we need to setup the DevStack toolbox:
```
cd /opt
git clone https://git.openstack.org/openstack-dev/devstack
cd devstack
tools/create-stack-user.sh
cp samples/local.conf .
```

We need to configure the cluster features in the local.conf file
```
cd /opt/devstack
vim local.conf
```

Edit the *_PASSWORD variables to your need. If you want to use PostgreSQL instead of MySQL, use the setting ```DATABASE_BACKENDS=postgresql```. The cluster comes with a predefined set of features. If you need something to add, use the ```enable_service``` function for that. Here is a example for swift version 3:

```
enable_service swift3
```

After that, we can run the cluster for the first time:
```
su stack
cd /opt/devstack
./stack.sh
```

The first start will take a little while. If the startup-process crashes, you probably need to install additional software on your Ubuntu installation. If all went well, the script starts a screen session with all services and exits. If you want to shutdown the cluster (making changes on the local.conf), use the ```unstack.sh``` script.

# Testing

If you want to hack on the source code and provide a patch or pull request, please make sure you provide unit tests for the changed/added functionality and all other tests are still passed. To run the test suite:

Installation:
```
gem install mocha
gem install test
```

Running the whole test suite:
```
cd test
./runner.rb
```

Running a single test case:
```
cd test/unit
ruby servers_test.rb
```

# Working with the console
To use irb to test out some concepts or code snippets, run ``bundle console`` inside the project folder to preload the source.