Welcome to Concord!

# User workflow for v0.1.1

![v0.1.0-user-workflow](https://ipfs.io/ipfs/QmYxog6cdcEgLEYzzsKCSCjrNdiM6SPfkjtUV6Vd2gFChf)

This Whimsical board is accessible at [https://whimsical.com/main-h1ifYnZxGyWdQ5E6y92R4](https://whimsical.com/main-h1ifYnZxGyWdQ5E6y92R4).

## Description

- I join a Discord server
- The admins make me a member (a specific Discord role)
- I have access to the voting channel
- I get myself an Ethereum address (using [Torus Discord login](https://app.tor.us/) or any)
- I declare my Ethereum address

##### Submit a proposal

- I submit a proposal asking for an amount labeled in the DAOs currency of choice
- The other members vote by clicking the "Yay" or "Nay" buttons
- I get the money in cash*
- *Once the proposal is passed, the proposer will receive ETH or stable tokens (DAI etc.) from the DAO Treasury. The tokens here are different from community tokens.

##### Claim a task

- I claim a task that I performed
- The other members vote by clicking the "Yay" or "Nay" buttons
- I get the requested amount of tokens*
- *The claim function will launch the minting of community tokens, the claimer will receive the requested amount of community tokens for their contributions.

##### Tip someone

- As a member, I can tip another user in Discord
- As a non-member, I first need to top up my account

# Voting

A **member** is a voting user.

There will be 3 different types of in-Discord votes:

- **Claim tokens** for a specific task (`claimTask()` function)
- **Request ETH** from the treasury (`executeProposal()` function)
- **Add a new member** (`registerMember()` to be implemented in the bot)

# Tokenomics

Describes what's already in the [smart contract](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol). Everything is in the discussion.

The contract inherits from Open Zeppelin's [ERC20.sol](https://github.com/AllForClimate/concord/blob/19ee8a80712d5c123357070f290a36f1e9095d09/contracts/Concord.sol#L4).

In the contract, all the functions restricted to `onlyOwner` are triggered by the Discord bot. 

Tokens are **minted** in these functions: 

- [`registerMember()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L37)
- [`claimTask()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L47)
- [`give()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L56)

Tokens are **burnt** in this function: 

- [`rageQuit()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L90)

Tokens are **transferred** in these functions: 

- [`topup()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L74)
- [`withdraw()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L79)

## Donations

- Anyone can donate to DAO, meaning send ETH to the contract ([`receive()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L51) or [`give()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L55) functions).
- Anyone sending ETH to the contract receives the exact same amount in community tokens.
- A donor (token holder) does not automatically become a member (a voting user).

## Cashing out

When a token holder sends tokens to the contract, (1) the tokens are burnt and (2) the sender gets a proportion of the ETH held in the contract. Here's the calculation of the [`rageQuit()`](https://github.com/AllForClimate/concord/blob/main/contracts/Concord.sol#L88) function:

`amount of ETH transferred from the contract` = `ETH balance of the contract` / `tokens total supply` * `amount of tokens sent to the contract`

The `shutDown()` function is not implemented yet, but it will probably call the `rageQuit()` function to distribute the ETH held in the contract to all the token holders. 

## Top up & withdraw

Allows token holders to tip each other in Discord. 

- When a user tops up his account, the bot transfers the requested amount of token from the user wallet to the contract and increases the user's _in-contract_ balance.
- Any user can withdraw the amount of token when he wants. The tokens are transferred from the contract to his wallet, and his _in-contract_ balance decreases.

# Security

Safeguards must be put in place to prevent the case where the bot owner modifies the code, including the rules of the vote. 