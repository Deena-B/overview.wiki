
# Create an ssh key so that you can push to github from a remote server


## Generate an ssh-key pair
Create a key pair for every server that you use
Create each key pair **on** the server where it will be used to avoid having to transport it. Transporting leads to additional points of vulnerability.

In a terminal window, on a mac or linux machine, use the command:

`ssh-keygen -t rsa`

See ssh-keygen [man pages](https://jlk.fjfi.cvut.cz/arch/manpages/man/ssh-keygen.1) for info.

`-t` means type 

In the manual, read `-b` bits

- Default is RSA and 2048 bits
- So, you didn't need `-t rsa` in the command above, but it's fine to have used it

The man page says "generally, 2048 bits is considered sufficient". 

In the manual, read `-E` fingerprint_hash

- Default is sha256
- Specifies the hash algorithm used when displaying key fingerprints

The `ssh-keygen` command generates a public and a private key called:

- id_rsa
- id_rsa.pub

Save the ssh keys in the default location.

It is good practice to enter a passphrase (like a password, but longer). Note it somewhere you can find it later, like Lastpass.

## Give your public key to Github

Use the `less` command to open your public key

`less /path/to/.ssh/id_rsa.pub`

- Copy the long key that shows in your terminal
- use `q` to exit `less`
  - `q` is often used to quit in linux

Paste the key into github
- Navigate to your github home page (github.com/your-user-name)
- Click on your profile image in the top right corner
- From the pull down menu, select 'Settings'
  - This takes you to `https://github.com/settings/profile`
- From the left hand sidebar, select 'SSH & GPG keys' 
  - This takes you to `https://github.com/settings/keys`
- Click `New SSH key`
- Give the key a title you associate with your remote server
- Paste your public key & click `Add SSH key`

## Ensure the repo that you want to push to uses an ssh address

Verify (or view) your repo's remote connections

`git remote -v `

If it says 

`origin https://github.com...`

Change it!

`git remote set-url origin git@github.com:YOURUSERNAME/REPO.git`








