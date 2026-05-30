# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.boot_timeout = 900

  if Vagrant.has_plugin? "vagrant-vbguest"
    config.vbguest.no_install  = true
    config.vbguest.auto_update = false
    config.vbguest.no_remote   = true
  end

  # VM1 - Balanceador de carga (HAProxy)
  config.vm.define :vm1 do |vm1|
    vm1.vm.box = "bento/ubuntu-20.04"
    vm1.vm.network :private_network, ip: "192.168.100.10"
    vm1.vm.hostname = "vm1-haproxy"
    vm1.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 2
    end
  end

  # VM2 - Servidor web1
  config.vm.define :vm2 do |vm2|
    vm2.vm.box = "bento/ubuntu-20.04"
    vm2.vm.network :private_network, ip: "192.168.100.11"
    vm2.vm.hostname = "vm2-web1"
    vm2.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end
  end

  # VM3 - Servidor web2
  config.vm.define :vm3 do |vm3|
    vm3.vm.box = "bento/ubuntu-20.04"
    vm3.vm.network :private_network, ip: "192.168.100.12"
    vm3.vm.hostname = "vm3-web2"
    vm3.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end
  end

end