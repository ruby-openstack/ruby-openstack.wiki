See the class definitions for documentation on specific methods and operations.

```
  require 'openstack'

  >> os = OpenStack::Connection.create(:username => USERNAME, :api_key => API_KEY, :authtenant => TENANT, :auth_url => API_URL, :service_type => "compute")

  # Get a listing of all current servers
  >> os.servers
  => [{:name=>"Server1", :id=>110917}]

  # Access a specific server
  >> server = os.server(110917)
  >> server.name
  => "Server1"
```

  # See what type of server this is
```
  >> server.flavor.name
  => "256 server"
  >> server.image.name
  => "Ubuntu 8.04.2 LTS (hardy)"
```

  # Soft-reboot the server

```
  >> server.reboot
  => true
```

  # Create a new 512MB CentOS 5.2 server.  The root password is returned in the adminPass method.

```
  >> image = os.get_image(8)
  => #<OpenStack::Compute::Image:0x1014a8060 ...>, status"ACTIVE"
  >> image.name
  => "CentOS 5.2"
  >> flavor = os.get_flavor(2)
  => #<OpenStack::Compute::Flavor:0x101469130 @disk=20, @name="512 server", @id=2, @ram=512>
  >> flavor.name
  => "512 server"
  >> newserver = os.create_server(:name => "New Server", :imageRef => image.id, :flavorRef => flavor.id)
  => #<OpenStack::Compute::Server:0x101433f08 ....
  >> newserver.status
  => "BUILD"
  >> newserver.progress
  => 0
  >> newserver.adminPass
  => "NewServerMbhzUnO"
  >> newserver.refresh
  => true
  >> newserver.progress
  => 12
```

  # Create a new server and specify the keyname and security_groups to be used (dependent on provider support for these API extensions):

```
  >> server = os.create_server({:imageRef=>14075, :flavorRef=>100, :key_name=>"my_default_key", :security_groups=>["test", "default"], :name=>"marios_server"})
  => #<OpenStack::Compute::Server:0x101433f08 ....
  >> server.key_name
  => "my_default_key"
  >> server.security_groups
```

  # Delete the new server

```
  >> newserver.delete!
  => true
```