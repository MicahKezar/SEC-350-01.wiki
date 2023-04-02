# VPN Project
For my VPN Project, I decided to use Wireguard to make a VPN server on our Jump box. For a peer, I also installed Wireguard on Traveller to use as a peer. I then created the proper firewall rules to allow the traffic from Traveller to be able to reach MGMT02. The steps below will be how to recreate the setup.

## Getting Started: Downloading Wireguard
First things first, we want to install wireguard on our Jump (Ubuntu) box. To do this, we run:
```
sudo apt update
sudo apt install wireguard
```

Now that Wireguard is installed, we want to create our sets of keys. Normally, it would be bad practice to store the client side keys on the server side, but for the sake of both simplicity, and for the fact this is an end-to-end connection, this information is "fine" to be stored on the server side. To maximize security, it would be important to keep the client-side keys on the Traveller box.

To create these keys, we want to run:
```
wg genkey | tee serverprivatekey | wg pubkey > serverpublickey
wg genkey | tee clientprivatekey | wg pubkey > clientpublickey
```

## Creating the Wireguard Configuration File
Next, we must create our Wireguard config file. To do so, simply use your editor of choice (vi is superior), and run:
```
sudo vi /etc/wireguard/wg0.conf
```
Within this newly created config file, we will want to use these configurations:

<img width="716" alt="image" src="https://user-images.githubusercontent.com/71364527/229372891-bf62d2a0-2419-47f6-956a-cf43d3fb15c0.png">


