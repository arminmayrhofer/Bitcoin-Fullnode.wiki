# Introduction
This guide will walk you through setting up and succesfully running of a Bitcoin Core Node on an Odroid HC1 from start to finish.

## Audience
In order to make most use of this guide, you should be computer literate and have a healthy interest for technology. It's our aim that you will be able to follow this guide without any software development background, although this will help.

## How to use this guide
Each section of this guide will outline the type of work that we are doing and which equipment is required. 
It wil also outline a approximate time needed to work through the steps. The time will vary based on your experience level and other factors like internet bandwith etc.

# Prerequisites
## Software
You will learn how to install the relevant components required for setting up and running a full node
* Ubuntu or other Linux distribution.
* Debian as your Full Node OS

## Hardware
The Bitcoin full node includes all transactions and block since the genesis block aka the beginning of the Bitcoin mainnet went online. While you can run a full node is a truncated node called 'prune mode' the full node is as of this writing about 160 GB large ([Blockchain Size Chart](https://blockchain.info/charts/blocks-size?timespan=all)) and increase roughly 150 MG per day.
To allow sufficient computing power and low cost we suggest this setup.
* Odroid HC1
* 500-1000 GB NAS-ready 2.5" harddrive
* 32 GB microSDHC Card
To save cost, you might be able to repurpose existing microSD cards or harddrives. Especially harddrives are abundantly in use as external USD-harddrives or inside laptops. Check your drawers.

Please note that these are purely the expressions of our personal points of views and not purchase recommendations.

***
NEXT CHAPTER: [Setting up Ubuntu](https://github.com/arminmayrhofer/Bitcoin-Fullnode/wiki/Setting-up-Ubuntu)