Vagrant.configure("2") do |config|
  # Use Ubuntu 22.04 LTS
  config.vm.box = "ubuntu/jammy64"

  # VM name for easy identification
  config.vm.hostname = "VagrantVM"

  # Private network (can be accessed from host)
  config.vm.network "private_network", ip: "192.168.56.10"

  # Optional: synced folder (maps current project folder to /vagrant_data)
  config.vm.synced_folder ".", "/vagrant_data"

  # VirtualBox provider settings
  config.vm.provider "virtualbox" do |vb|
    vb.name = "Ubuntu22_Vagrant_VM"
    vb.memory = 2048        # Allocate 2 GB RAM for smoother performance
    vb.cpus = 2             # Use 2 CPUs for faster provisioning
  end

  # Provisioning script (runs once when the box is created)
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update -y
    apt-get install -y apache2
    systemctl enable apache2
    systemctl start apache2
    echo "<h1>Hello from Vagrant Ubuntu 22.04! Arjun 991754307</h1>" > /var/www/html/index.html
  SHELL
end
