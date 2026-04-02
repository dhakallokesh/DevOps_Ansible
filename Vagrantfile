Vagrant.configure("2") do |config|
  config.vm.box = "almalinux/9"
  
  nodes = {
    "master"  => "192.168.56.10",
    "worker1" => "192.168.56.11",
    "worker2" => "192.168.56.12"
  }

  nodes.each do |name, ip|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip
      node.vm.provider "virtualbox" do |vb|
        vb.memory = "4096"
        vb.cpus = 4
      end
      
      node.vm.provision "shell", inline: <<-SHELL
        # Set password for vagrant user
        echo "vagrant:vagrant" | chpasswd
        # Enable password authentication in SSH
        sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config
        systemctl restart sshd
      SHELL
    end
  end
end
