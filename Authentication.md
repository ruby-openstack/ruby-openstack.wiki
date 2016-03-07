Currently supports both v1.0 and v2.0 (keystone) auth.

Use ```OpenStack::Connection.create``` to get a handle to an OpenStack service - set the ```:service_type``` parameter to 'compute', 'object-store', 'volume' or 'network' (defaults to 'compute'). If the requested service is not deployed the gem will throw a ```OpenStack::Exception::NotImplemented``` (501) - e.g. ```:service_type``` is 'object-store' but swift service isn't deployed.

The ```OpenStack::Connection.create``` class method is a factory constructor which will return the appropriate Connection object, depending on the ```:service_type``` parameter passed with the options hash: set to either 'compute', 'volume', or  'object-store' (defaults to 'compute') - see below for examples.

Other parameters for the create method:

* ```:auth_url``` - the OpenStack service provider specific authentication url endpoint.
* ```:auth_method``` - the type of authentication to be used with the above auth_url - either 'password' (username/password, 'key' (ec2 style key/private key)  or 'rax-kskey'.
* ```:authtenant_name``` OR ```:authtenant_id``` - one of these MUST be specified when talking to a v2 authentication endpoint (keystone) - depending on whether you use tenant name (or tenant ID). Passing only ```:authtenant``` will result in that parameter being used as tenant name.
* ```:username``` - the username or public key (depending on auth_method)
* ```:api_key``` - the password or private key (depending on auth_method).


## User/Pass authentication
```
irb> require 'openstack'
irb> compute = OpenStack::Connection.create({
  :username => "herp@derp.net",
  :api_key=>"1234abcd", 
  :auth_method=>"password",
  :auth_url => "https://cloud:5000/v2.0/",
  :authtenant_name =>"herp@derp.net-default-tenant",
  :service_type=>"compute"})
irb> compute.authok?
=> true
```

## Auth with a key
```
irb> compute = OpenStack::Connection.create({
  :username => "AWHFDADHJ32EL6V23GFK",
  :api_key=>"jd823jFDJEY2/82jfhYteG52AKJAUEY184JHRfeR",
  :auth_method=> "key",
  :auth_url => "https://regionerer-g.go-bar.identity.dacloudfoo.herpy:13327/v2.0/",
  :authtenant_id =>"482195756462871",
  :service_type=>"object-store"})
```