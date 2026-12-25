# AZURE LAB 7: CONNECTING A REMOTE COMPUTER TO AZURE WITH A POINT-TO-SITE VPN

## Introduction

In this lab, I connect a single computer securely to a private Azure virtual network using a point-to-site VPN. After connecting, I reach a virtual machine that has no public IP address, using its private IP.

## The Business Problem

A small consulting firm keeps its internal application on an Azure virtual machine. The server has no public IP address, so it can't be reached from the internet. Staff who work from home still need to open that application from their own laptops.

Opening the server to the internet would expose it to attacks, and sending staff to the office just to use it defeats the point of working remotely.

## The Solution

Set up a point-to-site VPN. Each remote laptop creates an encrypted tunnel into the Azure virtual network, and from there it reaches the server using its private address. Access is controlled with certificates, so only laptops with a valid certificate can connect.

## Business Impact

- The server stays private and isn't exposed to the internet.
- Staff can work from anywhere with only a laptop and a VPN client.
- Traffic between the laptop and Azure is encrypted.
- No office hardware is needed, unlike a site-to-site VPN.
- Access can be removed for one laptop by revoking its certificate.

## Key Terms

- **VPN (Virtual Private Network):** an encrypted tunnel over the internet.
- **VPN gateway:** the Azure service that receives VPN connections into a virtual network.
- **GatewaySubnet:** the dedicated subnet where the VPN gateway lives.
- **Point-to-site (P2S):** a VPN that connects one computer to a virtual network.
- **Client address pool:** the private IP range given to computers while they are connected.
- **Root and client certificates:** the digital IDs that prove a laptop is allowed to connect.

## Lab Plan

1. Create the GatewaySubnet
2. Create the VPN gateway
3. Generate the certificates
4. Configure point-to-site
5. Install the VPN client
6. Create a private virtual machine
7. Connect and test

## Task 1: Create the GatewaySubnet

1. In the Azure portal, search for Virtual networks and open Divine-VNET.
2. Select Subnets under Settings, then select + Subnet.
3. Set the subnet purpose to Virtual Network Gateway. The name fills in as GatewaySubnet.
4. Set the starting address to 192.168.12.128 and the subnet size to /27.

![GatewaySubnet configuration](images/pic-01.png)

5. Select Add or Save.

![GatewaySubnet added](images/pic-02.png)

## Task 2: Create the VPN Gateway

1. Search for Virtual network gateways in the search bar.
2. Name it Divine-VPN-Gateway and choose the same region as Divine-VNET.
3. Set the gateway type to VPN.
4. Set the SKU to VpnGw2AZ. This gives a Generation 2 gateway, and the VPN type is route-based automatically.
5. Choose Divine-VNET as the virtual network. The subnet fills in as GatewaySubnet (192.168.12.128/27).

![VPN gateway basic configuration](images/pic-03.png)

6. For the public IP address, choose Create new and name it Divine-VPN-IP. The SKU is Standard and the assignment is Static.
7. Keep active-active mode, BGP, and Key Vault access disabled.
8. Select Review + create.

![VPN gateway public IP and advanced settings](images/pic-04.png)

9. Once validation passes, click Create. Deployment can take 30 to 45 minutes.

![VPN gateway deployment completed](images/pic-05.png)

## Task 3: Generate the Certificates

Run these on the Windows computer that will connect to Azure.

1. Open PowerShell.

2. This command creates a self-signed root certificate, which acts as the trusted authority:

```powershell
$cert = New-SelfSignedCertificate -Type Custom -KeySpec Signature `
-Subject "CN=P2SRootCert" -KeyExportPolicy Exportable `
-HashAlgorithm sha256 -KeyLength 2048 `
-CertStoreLocation "Cert:\CurrentUser\My" -KeyUsageProperty Sign -KeyUsage CertSign
```

![Root certificate generation](images/pic-06.png)

3. In the same PowerShell window, run this command to create a client certificate signed by the root:

```powershell
New-SelfSignedCertificate -Type Custom -DnsName P2SChildCert -KeySpec Signature `
-Subject "CN=P2SChildCert" -KeyExportPolicy Exportable `
-HashAlgorithm sha256 -KeyLength 2048 `
-CertStoreLocation "Cert:\CurrentUser\My" `
-Signer $cert -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.2")
```

![Client certificate generation](images/pic-07.png)

4. This command confirms both certificates are installed:

```powershell
Get-ChildItem -Path "Cert:\CurrentUser\My" | Where-Object { $_.Subject -like "*P2S*" } |
Select-Object Subject
```

![Certificate verification](images/pic-08.png)

5. Press Windows + R, type certmgr.msc, and press Enter.
6. Open Personal, then Certificates, and right-click P2SRootCert.

![Certificate Manager root certificate](images/pic-09.png)

7. Select All Tasks, then Export.
8. Choose No, do not export the private key.
9. Choose Base64 encoded X.509 (.CER).

![Certificate export options](images/pic-10.png)

10. Save the file as P2SRootCert.cer.

![Certificate export file location and completion](images/pic-11.png)

11. Open P2SRootCert.cer in Notepad.

![Root certificate opened in Notepad](images/pic-12.png)

12. Copy only the text between the BEGIN CERTIFICATE and END CERTIFICATE lines.

## Task 4: Configure Point-to-Site

1. Open Divine-VPN-Gateway and select Point-to-site configuration under Settings.
2. Select Configure now.

![Point-to-site configuration](images/pic-13.png)

3. Set the address pool to 172.16.201.0/24. Note: The address pool is the private range assigned to computers while they're connected. It must not overlap the virtual network (192.168.12.0/24) or the home network.
4. Set the tunnel type to OpenVPN (SSL).
5. Set the authentication type to Azure certificate.
6. Under root certificates, name it P2SRootCert.
7. Paste the certificate text from Task 3 into Public certificate data.
8. Select Save and wait for the notification that it finished.

![Point-to-site settings saved](images/pic-14.png)

## Task 5: Install the VPN Client

1. On the Point-to-site configuration page, select Download VPN configuration package.

![Download VPN configuration package](images/pic-15.png)

2. Wait for the download to finish, then extract the downloaded zip file.

![Extracted VPN configuration package](images/pic-16.png)

3. Open the Microsoft Store, search for Azure VPN Client, and install it.

![Azure VPN Client in Microsoft Store](images/pic-17.png)

4. Open Azure VPN Client and select +, then Import.
5. Browse to the extracted AzureVPN folder and select azurevpnconfig.xml.
6. Select Save to import the VPN profile.

![Import and save VPN profile](images/pic-18.png)

![Imported VPN profile](images/pic-19.png)

## Task 6: Create a Private Virtual Machine

1. Search for Virtual networks and open Divine-VNET.
2. Select Subnets under Settings, then select + Subnet.
3. Name it Divine-Subnet-1.
4. Set the starting address to 192.168.12.0 and the subnet size to /26.
5. Select Add or Save.

![Private VM subnet configuration](images/pic-20.png)

![Private VM subnet added](images/pic-21.png)

6. Search for Virtual machines in the search bar and select Create.
7. Choose the same resource group as Divine-VNET and name it Divine-VM.
8. Choose the same region as Divine-VNET, select Windows Server 2025 Datacenter, and choose a small size such as D2ns_v6.
9. Create a username and a strong password and save them.
10. Set Public inbound ports to None.
11. On the Networking tab, choose Divine-VNET and Divine-Subnet-1.
12. Set Public IP to None.
13. Select Review + create. then Create.
14. Select Go to resource.

![Private VM deployment completed](images/pic-22.png)

Note the private IP address from the Overview page: 192.168.12.4.

## Task 7: Connect and Test

1. In the Azure portal, open Divine-VM and select Start.
2. Note its private IP address on the Overview page.
3. In the Azure VPN Client, select the profile and select Connect.

![VPN connection established](images/pic-23.png)

4. In PowerShell, run this command to see the VPN address your computer received:

```powershell
Ipconfig
```

![VPN client IP address](images/pic-24.png)

5. This command checks that the VM's Remote Desktop port is reachable through the tunnel:

```powershell
Test-NetConnection 192.168.12.4 -Port 3389
```

![Remote Desktop port connectivity test](images/pic-25.png)

6. Press Windows + R, type mstsc, and press Enter.
7. Enter 192.168.12.4 and select Connect.

![Remote Desktop Connection](images/pic-26.png)

8. Sign in with the VM username and password.

![Remote desktop session and Server Manager](images/pic-27.png)

9. Inside the VM, open PowerShell and run:

```powershell
hostname
```

![Hostname verification inside the VM](images/pic-28.png)

## Production Considerations

- **Authentication:** this lab uses a self-signed root certificate. In a business environment, certificates would be issued by the organization's own certificate authority and deployed to devices by IT, or users would sign in with Microsoft Entra ID, which supports multi-factor authentication and Conditional Access.
- **Access control:** only the users who need access would be allowed to connect, and network security group rules would limit which servers and ports they can reach.
- **Certificate management:** certificates would be tracked for expiry, and a lost laptop's certificate would be revoked.
- **Scale:** point-to-site suits individual remote users. Connecting whole offices is done with site-to-site VPN or ExpressRoute.

## Conclusion

I created a VPN gateway, set up certificate authentication and connected my computer to a private Azure network. I then reached a VM that has no public IP, using only its private address.
