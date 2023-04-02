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
<img width="716" alt="image" src="https://user-images.githubusercontent.com/71364527/229373273-7c20ef71-4c76-421f-9a9c-116575ece2f3.png">

Essentially the PreUp commands will run before the interface is up, and the PostDown commands will run after the interface is shut off. Within these commands, we define the MGMT02 Address to ensure the peer will be able to access it. We also define our custom range of IP's to be used by the VPN (10.0.20.x), and define who our peer (Traveller) will be.

(Credit to Abijah for helping me with the iptable commands within PreUp and PostDown. My original commands were using PostUp and PreDown to PostRoute to the eth0 interface, instead of using DNAT to MGMT02)

Also, make sure the port is allowed through:
```
sudo ufw allow 51820/udp
sudo ufw allow OpenSSH
sudo ufw disable
sudo ufw enable
```

## Firewall configurations
In order to ensure that Traveller will be able to communicate with Jump properly, we must add a firewall and NAT rule. 

### WAN-to-DMZ
<img width="440" alt="image" src="https://user-images.githubusercontent.com/71364527/229373858-f08a6aea-003d-4c66-80bb-1cef8a8586c7.png">

Here, we're just allowing the Wireguard port to pass through the firewall to redirect to the Jumpbox IP. 

### NAT Rule
<img width="358" alt="image" src="https://user-images.githubusercontent.com/71364527/229373947-dd07158f-2a4a-44eb-a76c-60a10c4fdf99.png">

This is our NAT Destination Rule to allow port 51820/udp to be translated to the Jumpbox.

## Start Wireguard Server

```
sudo systemctl enable wg-quick@wg0.service
sudo systemctl start wg-quick@wg0.service
```

## Create Peer
On Traveller, browse to Wireguard and download it from their website. Once installed, we can create a tunnel with its own config. It's important to make sure the configurations coincide with the configurations we already created for the server. Also, make sure to use the right Keypairs!

<img width="361" alt="image" src="https://user-images.githubusercontent.com/71364527/229374489-10e0f32a-8935-4e60-9781-856a20d5517c.png">
(Credit to Abijah for pointing out to me that I can use open AllowedIP ranges for the client)
<br>
<br> Now that this is all configured, you should be able to (theoretically) connect to the VPN and RDP to MGMT02 (172.16.200.11)

<br><img width="588" alt="image" src="https://user-images.githubusercontent.com/71364527/229375608-a0c10d8f-f0ff-48bd-9a90-b7ea0ae2855b.png">


