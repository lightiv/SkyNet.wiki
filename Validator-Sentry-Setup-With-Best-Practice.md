### Note: 
Install your Sentry/Validator on an enterprise class server.  I am using Google Cloud for my Validator and one of my 3 Sentries.

### Config.toml notes:

This tells the node whether to gossip via "peer-exchange reactor" your validator's node address:

For a Validator:  

     ```pex = false```                # This will keep your validator private  
     ```max_open_connections = 3```   # These are for you Sentries only  

For a Sentry:     

     ```pex = true```                 # We want to share these to make the network resilient and connections available  
     ```max_open_connections = 20```   # These connections are for other nodes and 3rd parties such as Exchanges and Wallet providers
     ```private_peer_ids = <TENDERMINT_NODE_ID_OF_YOUR_VALIDATOR>``` Prevents your Validator node address from being gossiped by the Sentry
     ```laddr = "tcp://0.0.0.0:26667"```  #Note we have to change the default 26657 to 26667 for NGINX rate control (DDoS protection) config coming later. 
     ```persistent_peers = <PEERS_PROVIDED_BY_AKASH_AND_YOUR_VALIDATORS_AND_SENTRIES>``` # You will open connections to the servers in this list

For Both:  

     ```unconditional_peer_ids = "<YOUR_VALIDATORS_AND_SENTRIES>"```  # NOTE: These are the **Tendermint IDs only and not IP address:port** and you always accept connections  
     ```prometheus = true```     # Allow monitoring metrics via Prometheus
     ```prometheus_listen_addr = ":26660"```     # Uncomment this to set the listening port for prometheus
     ```max_open_connections = 20```   # These are for public connections


***

We have harden our Linux installation and now we can begin with our installation

### CAUTION:

Not ensuring the following caused my validator and sentry to fail during mainnet 1.  This was generally and unknown issue at the time but I was the unlucky one to run into it.  Thanks to "Simo | AC" the issue was correctly identified.  I recommend Intel Cascade Lake (2019) generation of processor or newer.  

I am using Google Cloud N2 Compute Instance.

### First lets see that we have the needed instruction set:

Check Instruction Set:

```cat /proc/cpuinfo | grep flags```

Should have ```rdseed``` cpu instruction set listed

***

### Firewall Ports:

Outbound:

     Any  

Inbound:  

     SSH (22 or custom port) from your personal IP only  
     P2P (26656) from Anywhere  
     RPC (26657) from Anywhere  

***

### Next we are going to configure our ```.profile``` or ```~/.bash_profile``` and ```~/.bashrc``` files.

Note that ```.profile/.bash_profile``` should be called when you logon to a Linux session.  ```.bashrc``` will be called from ```.profile/.bash_profile```  This include when your start Akash as a service.

Insert the following lines at the bottom of your ```.bashrc``` file:

To open/create the file:  

```nano ~/.bashrc```

```
ulimit -n 65530

# The following ```go``` statements are option for the optional ```golang``` install below
export GOROOT=/usr/local/go
export GOPATH=/home/lightiv/go
export GOBIN=$GOPATH/bin
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/usr/local/go/bin:~/go/bin:/sbin:/bin:/snap/bin:~/bin:/home/lightiv/.local/bin:$GOROOT/bin:$GOPATH/bin:$GOBIN:$PATH"
```

To save the file:
```
CTRL+o and ENTER
CTRL+x
```

The following is optional but will give your a colorful terminal window.  Note for my Google Cloud instance, this was already there so just add the above two lines to the bottom of the ```.bashrc``` file:  

```
# ~/.bashrc: executed by bash(1) for non-login shells.
# see /usr/share/doc/bash/examples/startup-files (in the package bash-doc)
# for examples

# If not running interactively, don't do anything
[ -z "$PS1" ] && return

# don't put duplicate lines in the history. See bash(1) for more options
# ... or force ignoredups and ignorespace
HISTCONTROL=ignoredups:ignorespace

# append to the history file, don't overwrite it
shopt -s histappend

# for setting history length see HISTSIZE and HISTFILESIZE in bash(1)
HISTSIZE=1000
HISTFILESIZE=2000

# check the window size after each command and, if necessary,
# update the values of LINES and COLUMNS.
shopt -s checkwinsize

# make less more friendly for non-text input files, see lesspipe(1)
[ -x /usr/bin/lesspipe ] && eval "$(SHELL=/bin/sh lesspipe)"

# set variable identifying the chroot you work in (used in the prompt below)
if [ -z "$debian_chroot" ] && [ -r /etc/debian_chroot ]; then
    debian_chroot=$(cat /etc/debian_chroot)
fi

# set a fancy prompt (non-color, unless we know we "want" color)
case "$TERM" in
    xterm-color) color_prompt=yes;;
esac

# uncomment for a colored prompt, if the terminal has the capability; turned
# off by default to not distract the user: the focus in a terminal window
# should be on the output of commands, not on the prompt
force_color_prompt=yes

if [ -n "$force_color_prompt" ]; then
    if [ -x /usr/bin/tput ] && tput setaf 1 >&/dev/null; then
        # We have color support; assume it's compliant with Ecma-48
        # (ISO/IEC-6429). (Lack of such support is extremely rare, and such
        # a case would tend to support setf rather than setaf.)
        color_prompt=yes
    else
        color_prompt=
    fi
fi

if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi
unset color_prompt force_color_prompt

# If this is an xterm set the title to user@host:dir
case "$TERM" in
xterm*|rxvt*)
    PS1="\[\e]0;${debian_chroot:+($debian_chroot)}\u@\h: \w\a\]$PS1"
    ;;
*)
    ;;
esac

# enable color support of ls and also add handy aliases
if [ -x /usr/bin/dircolors ]; then
    test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
    alias ls='ls --color=auto'
    #alias dir='dir --color=auto'
    #alias vdir='vdir --color=auto'

    alias grep='grep --color=auto'
    alias fgrep='fgrep --color=auto'
    alias egrep='egrep --color=auto'
fi

# some more ls aliases
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'

# Alias definitions.
# You may want to put all your additions into a separate file like
# ~/.bash_aliases, instead of adding them here directly.
# See /usr/share/doc/bash-doc/examples in the bash-doc package.

if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi

# enable programmable completion features (you don't need to enable
# this, if it's already enabled in /etc/bash.bashrc and /etc/profile
# sources /etc/bash.bashrc).
#if [ -f /etc/bash_completion ] && ! shopt -oq posix; then
#    . /etc/bash_completion
#fi
```  

Now lets configure our ```.profile/.bash_profile``` file.  Good news, for my Google Could and Ubuntu 20.04 installation the file was already configured to call ```.bashrc```.  If not, just create the file and paste the following into it.  You should create it in your $HOME directory:

To open/create the file

```nano ~/.profile```

```
# ~/.profile: executed by Bourne-compatible login shells.

if [ "$BASH" ]; then
  if [ -f ~/.bashrc ]; then
    . ~/.bashrc
  fi
fi

mesg n 2> /dev/null || true
```

To save the file:
```
CTRL+o and ENTER
CTRL+x
```

***
#### We are going to use the binaries and as such, we do not need ‘go’ for the godownloader method of downloading and installing them.  Nor do we need to build from source.

#### Note that `go` may be needed for future upgrades so I am providing it here as an **optional** step:

Install Go

Download the latest version of go for you installation.

https://golang.org/dl/
```
cd ~/
sudo wget https://golang.org/dl/go1.15.8.linux-amd64.tar.gz
```

Extract it into /usr/local, creating a Go tree in /usr/local/go.
```
sudo tar -C /usr/local -xzf go1.15.8.linux-amd64.tar.gz
rm go1.15.8.linux-amd64.tar.gz
```

### Now for what we came here for!

##### Install the Akash Binaries 

INSTALL TO. ‘~/bin/’ WITH:

Download the binaries

```wget https://github.com/ovrclk/akash/releases/download/v0.10.0/akash_0.10.0_linux_amd64.zip```

Install:

```
cd ~/

mkdir bin 

unzip akash_0.10.0.zip  

mv ~/akash_0.10.0_linux_amd64/akash* ~/bin  

rm akash_0.10.0_linux_amd64 –r -f  

rm akash_0.10.0*.zip  
```

Configure some extra client settings:

```
cd ~/

akashctl config chain-id akashnet-1 
akashctl config output json
akashctl config indent true
akashctl config trust-node true
```

The above commands will customize the akashctl utility with configuration saved under $HOME/.akashctl/config/config.toml

### Now you have the option to install a Sentry or Validator node:

***
### SENTRY NODE INSTALL - VALIDATOR INSTALLATION IF AFTER THIS SECTION

#### Initialize the blockchain:

```cd ~/

akashd init <GIVE_YOUR_SENTRY_A_NAME> --chain-id akashnet-1
```

The above command will create the necessary configurations under ~/.akashd with the below structure:  

├── config  
│ ├── app.toml  
│ ├── config.toml  
│ ├── genesis.json  
│ ├── node_key.json  
│ └── priv_validator_key.json  
└── data  
└── priv_validator_state.json  

