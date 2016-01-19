  # Get list of keypairs for current tenant/account:
  >> os.keypairs
  => { :key_one => {  :fingerprint  =>  "3f:12:4d:d1:54:f1:f4:3f:fe:a8:12:ec:1a:fb:35:b2",
                      :public_key   =>  "ssh-rsa AAAAB3Nza923kJ  ...
                      :name         =>  "key_one"},
       :key_two =>  { ... },
      ... }

  # Create new keypair:
  >> os.create_keypair({:name=>"test_key"})
  => {  :name         =>  "test_key",
        :fingerprint  =>  "f1:f3:a2:d3:ca:75:da:f1:06:f4:f7:dc:cc:7d:e1:ca",
        :user_id      =>  "dev_41247879706381",$
        :public_key   =>  "ssh-rsa AAAAB3NzaC1y    ...
        :private_key  =>  "-----BEGIN RSA PRIVATE KEY-----\nMIICXwIBA ... -----END RSA PRIVATE KEY-----\n"
     }

  # Import keypair:
  >> os.create_keypair({:name=>"test_key_imported", :public_key=>"sh-rsa AAAAB3Nza923kJ  ..."})
  => {  :name         =>  "test_key_imported",
        :fingerprint  =>  "f1:f3:a2:d3:ca:75:da:f1:06:f4:f7:dc:cc:7d:e1:ca",
        :user_id      =>  "dev_41247879706381",$
        :public_key   =>  "ssh-rsa AAAAB3Nza ...
     }

  # Delete Keypair:
  >> os.delete_keypair("test_key_imported")
  => true