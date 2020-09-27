I explain an easy way and a hard way to add the x42 tipbot to discord, both have **pros/cons at the end**.

# Easy Way
Have an admin of the server add the setup and configured x42 tipbot:

https://discord.com/api/oauth2/authorize?client_id=755172394548854824&permissions=2048&scope=bot

# Not as easy way:
_Note: I wrote this guide using **Ubuntu 20.04.1 LTS** It may or may not work on other distros._

1. Install the x42 wallet on your Desktop and on your Ubuntu installation.
   * Get latest xCore For your Desktop: ([Windows](https://github.com/x42protocol/xCore/releases/download/v5.0.0-b21/xCore-v5.0.0-b21-win.exe))([Linux](https://github.com/x42protocol/xCore/releases/download/v5.0.0-b21/xCore-v5.0.0-b21-linux-amd64.deb))([Mac](https://github.com/x42protocol/xCore/releases/download/v5.0.0-b21/xCore-v5.0.0-b21-mac.dmg))
   * Get latest xCore for your ubuntu by running the following command:
`wget https://github.com/x42protocol/xCore/releases/download/v5.0.0-b21/xCore-v5.0.0-b21-linux-amd64.deb`

2. Create the wallet (And back it up) on your desktop
   * Open xCore, and create your wallet.
   * **IMPORTANT: Write down your seed words and your recovery passphrase in more than one place, so that you can recover it later.**
   * ![image](https://user-images.githubusercontent.com/44410798/94372494-56330280-00bb-11eb-9311-03d11a26b380.png)
   


***

# Pros and Cons:

### Easy Way:
**Pros:**
* It's easy it setup and go
* It's maintained by the blockcore foundation, and is online without any hosting costs to keep it on 24/7.

**Cons:**
* You don't get the staking rewards for staking the funds.
* You do not have access to the configuration of the bots.

### Hard Way:
**Pros:**
* You keep the staking rewards, this can help offset the fee's of hosting.
* You have full control of the funds, and wallet. (_This can be a con if you don't properly secure the server the wallet is hosted on._)
* You can configure it however you want.

**Cons:**
* You have to pay to host it on a stable host so it can be available to your community 24/7
* You have to secure the server to make sure the funds stay safe, patching, make sure the wallet is in good health, etc..
