In order to communicate with github cafeteria-rating-system, you need to have permission. The communication is authenticated with a public key id_ed25519.pub which Jeff have installed on github.

If you run into error of denied or permission you can try below.

Setup:
Before following the steps below, you need to create the following folders to your C:\Users\[your_username]\dev and C:\Users\[your_username]\.ssh
Jeff will share with you both public and private keys **id_ed25519** and **id_ed25519.pub** files to copy to your .ssh folder you just made. 

PLease take note the passphrase. It might ask you for it when adding the secret key or communicating with git with the above id_ed25519. The passphrase below is tied to this particular pair of keys:

**passphrase:** "don't forget passphrase"


1. Open your git bash
2. enter "eval "$(ssh-agent -s)"" into your git bash window. What this does it to start your agent running. After executing you should see an Agent pid assignment like below.

# start the ssh-agent in the background
$ eval "$(ssh-agent -s)"
> Agent pid 59566

3. ssh-add ~/.ssh/id_ed25519  //This is the map the secret key to the agent. The agent is passed up to github during communication to the server to authenticate

