  # List all security groups:
  >> os.security_groups
  =>  { "1381" => { :tenant_id=>"12345678909876", :id=>1381, :name=>"default", :description=>"default",
                    :rules=> [
                        {:from_port=>22, :group=>{}, :ip_protocol=>"tcp", :to_port=>22,
                         :parent_group_id=>1381, :ip_range=>{:cidr=>"0.0.0.0/0"}, :id=>4902},
                             ]
                   },
        "1234" => { ... } }

  # Get a specific security group:
  >> os.security_group(1381)
  =>  { "1381" => { :tenant_id=>"12345678909876", :id=>1381, :name=>"default", :description=>"default",
                    :rules=> [
                        {:from_port=>22, :group=>{}, :ip_protocol=>"tcp", :to_port=>22,
                         :parent_group_id=>1381, :ip_range=>{:cidr=>"0.0.0.0/0"}, :id=>4902},
                             ]
                   }}

  #Create a new security group:
  >> os.create_security_group("devel_group", "all development machines")
  => {"9573"=>{:rules=>[], :tenant_id=>"46871569847393", :id=>9573, :name=>"devel_group", :description=>"all development machines"}}

  #Create a new security group rule - first param is id of the security group for this rule. Instead of :cidr you may specify :group_id to use another group as source:
  >> os.create_security_group_rule(9567, {:ip_protocol=>"tcp", :from_port=>"123", :to_port=>"123", :cidr=>"192.168.0.1/16" })
  => => {"27375"=>{:from_port=>123, :group=>{}, :ip_protocol=>"tcp", :to_port=>123, :parent_group_id=>9573, :ip_range=>{:cidr=>"192.168.0.1/16"}, :id=>27375}}

  #Delete a security group rule:
  >> os.delete_security_group_rule(27375)
  => true

  #Delete a security group:
  >>  os.delete_security_group(9571)
  => true