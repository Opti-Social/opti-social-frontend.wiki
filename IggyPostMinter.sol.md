The `IggyPostMinter` contract allows users to mint IggyPostNft1155 NFTs by paying with Ether (ETH). It provides functionality for minting NFTs, setting fees, managing addresses, and interacting with other contracts. It also provides functions for changing the DAO address, the developer's address, and the dev fee updater's address.

### Contract Functions

#### Write Functions

 The `mint` function allows users to mint IggyPost NFTs by paying with ETH. It takes the following parameters as inputs:

   - `_postId`: The ID of the post.
   - `_author`: The address of the post author.
   - `_nftReceiver`: The address of the receiver of the NFT.
   - `_referrer`: The address of the referrer who referred the minting.
   - `_textPreview`: A text preview associated with the minted NFT.
   - `_quantity`: The quantity of NFTs to mint.

#### Owner Functions

- **`changeDaoFee`**: This function allows the contract owner to change the DAO fee percentage.
- **`changeEnumAddress`**: This function allows the contract owner to change the address of the enumeration contract.
- **`changeReferrerFee`**: This function allows the contract owner to change the referrer fee percentage.
- **`recoverERC20`**: This function allows the contract owner to recover any mistakenly sent ERC-20 tokens.
- **`toggleEnumEnabled`**: This function allows the contract owner to toggle the enumeration feature on/off.
- **`togglePaused`**: This function allows the contract owner to toggle the minting feature on/off.
- **`withdraw`**: This function allows the contract owner to withdraw the native coins (ETH) from the contract.

#### Other Write Functions

- **`changeDaoAddress`**: This function allows the DAO address to be changed by the current DAO address.
- **`changeDevAddress`**: This function allows the developer's address to be changed by the current developer address.
- **`changeDevFeeUpdaterAddress`**: This function allows the dev fee updater's address to be changed by the current dev fee updater address.
- **`changeDevFee`**: This function allows the dev fee percentage to be changed by the dev fee updater.

### State Variables

- **`daoAddress`**: The address of the DAO (community) that receives the DAO fee.
- **`devAddress`**: The address of the developer (Iggy team) that receives the dev fee.
- **`devFeeUpdaterAddress`**: The address that can update the dev fee percentage.
- **`postAddress`**: The address of the `IggyPostNft1155` contract for interacting with IggyPost NFTs.
- **`enumAddress`**: The address of the `IggyPostEnumeration` contract for storing enumeration statistics.
- **`enumEnabled`**: A boolean flag indicating whether the enumeration feature is enabled.
- **`paused`**: A boolean flag indicating whether the minting feature is paused.
- **`daoFee`**: The percentage of each minting payment that goes to the DAO as a fee.
- **`devFee`**: The percentage of each minting payment that goes to the developer as a fee.
- **`referrerFee`**: The percentage of each minting payment that goes to the referrer as a fee.

### Events

- **`MintPost`**: This event is emitted when a post NFT is minted. It includes the NFT receiver address, post ID, author address, and quantity minted.

## Usage example

Here's an example of how you can use JavaScript with ethers.js library to interact with the `mint` function of the `IggyPostMinter` contract:

```javascript
await minterContract.mint(
  postId, // post ID
  authorAddress, // post author
  userAddress, // NFT receiver
  referrerAddress, // referrer (if none, send 0x0 address)
  textPreview, // text preview (shorter version of the post text, e.g. up to 140 chars)
  quantityOne, // how many NFTs to mint
  { 
    value: price // price in wei
  }
);
```
