Ruby Openstack Compute, Object-Store, Block Storage and Network bindings for the [OpenStack API](http://api.openstack.org/api-reference.html). It supports Keystone Authentication (v1.0 and v2.0), Nova and Swift.

# Getting Started

# Oen Stack Projects

## Keystone
[[Authentication]]

## Nova
[[Compute]]

## Extensions

  # Get info on extensions offered by the given OpenStack provider:
  >> os.api_extensions
  => { :os-keypairs     =>  { :links=>[], :updated=>"2011-08-08T00:00:00+00:00", :description=>"Keypair Support",
                              :namespace=>"http://docs.openstack.org/ext/keypairs/api/v1.1", :name=>"Keypairs",
                              :alias=>"os-keypairs" },
       :os-floating_ips =>  { :links=>[], :updated=>"2011-06-16T00:00:00+00:00", :description=>"Floating IPs support",
                              :namespace=>"http://docs.openstack.org/ext/floating_ips/api/v1.1", :name=>"Floating_ips", :alias=>"os-floating-ips"},
        ... }
* [[Volumes]]
* [[Floating IPs]]
* [[Security Groups]]
* [[Keypairs]] 

## Neutron (Quantum)
[[Network]]

## Swift
[[Object Storage]]

## Cinder
[[Block Storage]]

## Glance
Not implemented

# Authors
* Marios Andreou (marios@redhat.com)
* Dan Prince (dprince@redhat.com)
* Naveed Massjouni (naveedm9@gmail.com)
* Aaron Fischer (aaron.fischer@marbis.net)
* Alexander Birkner (alexander.birkner@marbis.net)

Initial code checkin on May 23rd 2012 - code refactored from and based on the Rackspace [Cloud Servers gem](https://github.com/rackspace/ruby-openstack-compute) and [Rackspace Cloud Files gem](https://github.com/rackspace/ruby-cloudfiles). Since Nov 2015 maintained by [Marbis GmbH](http://nitrado.net/).

# License

See COPYING for license information.