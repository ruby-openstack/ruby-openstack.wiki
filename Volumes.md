  #Attach a volume to a server - params in order are: server_id, volume_id, attachment_point

  >> os.attach_volume(704289, 90805, "/dev/sde")
  => true

  #List attachments for a server:

  >> os.list_attachments 704289
  => {:volumeAttachments=>[{:device=>"/dev/sde", :serverId=>704289, :id=>90805, :volumeId=>90805}]}

  #Detach volume from server - params in order are server_id and attachment_id
  >> os.detach_volume(704289, 90805)
  => true