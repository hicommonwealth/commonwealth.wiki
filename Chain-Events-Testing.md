# Testing Voting
## Governor Bravo
1. `cd packages/chain-events/eth/`
2. `hardhat node`
3. Switch to a new terminal and run `yarn deploy-bravo`
4. Switch to a new terminal and run `CHAIN=hardhat-local yarn start-all`
5. Switch to a new terminal and run `yarn start-consumer` from `packages/commonwealth`
5. Run the command printed by (3) in the same terminal as (3).
6. Open [localhost:8080/hardhat-local][1]
7. Vote on the created proposal!
8. Run `yarn clean-up-bravo` to remove the database records related to `hardhat-local`.


[1]: http://localhost:8080/hardhat-local/