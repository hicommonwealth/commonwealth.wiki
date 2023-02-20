# Testing Voting
## Governor Bravo
1. Navigate to `packages/chain-events/eth/` and run `hardhat node`
3. Switch to a new terminal, navigate to `packages/chain-events/`, and run `yarn deploy-bravo [your wallet address]`

4. Wait for step 3 to finish then switch to a new terminal, navigate to `packages/chain-events/`, and  run `CHAIN=hardhat-local yarn start-all`.
5. Switch to a new terminal, navigate to `packages/commonwealth`, and run `yarn start-consumer`
6. Switch to a new terminal, navigate to `packages/commonwealth`, and run `yarn start`

(4-6). Alternatively, you can run `CHAIN=hardhat-local yarn start-all` from root but restarting chain-events to reset will mean having to reload every service.

5. Wait for steps 4-6 to finish initializing then run the command printed by step 3 in the same terminal as 3 to create a proposal.
6. Open [localhost:8080/][1] and login.
7. Navigate to [localhost:8080/hardhat-local/][2] and join the community. This step might be bugged so refresh to join once clicking the button.
7. Vote on the created proposal!
8. Run `yarn clean-up-bravo` to remove the database records related to `hardhat-local`.


[1]: http://localhost:8080/
[2]: http://localhost:8080/hardhat-local/