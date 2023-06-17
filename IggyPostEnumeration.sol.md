# IggyPostEnumeration

The `IggyPostEnumeration` contract is a smart contract that keeps track of the minting activity for Post NFTs. It maintains information about the minted post IDs, the amount of wei paid by each user for minting posts, and the amount of wei earned by authors for each post ID.

## Contract Variables

- `minterAddress` (public address): The address of the post minter contract responsible for minting Post NFTs.
- `getMintedPostIds` (mapping(address => uint256[])): This mapping stores the minted post IDs for each user. It allows retrieving a list of post IDs minted by a specific user.
- `getMintedWei` (mapping(address => uint256)): This mapping stores the total amount of wei paid by each user for minting posts.
- `weiEarnedByAuthorPerPostId` (mapping(uint256 => uint256)): This mapping stores the total amount of wei earned by the author for each post ID.
- `postMintedCounter` (mapping(uint256 => uint256)): This mapping stores the number of times a post has been minted.

## Events

The contract emits the following event:

- `MinterAddressChanged(address indexed user, address minterAddress)`: Fired when the post minter contract address is changed. It indicates the user who triggered the change and the new minter address.

## Public and External Functions

### `getMintedPostIdsArray()`

```solidity
function getMintedPostIdsArray(address _user) external view returns (uint256[] memory)
```

This external view function returns an array of minted post IDs for a specific user. It takes the user's address as a parameter and returns an array of `uint256` post IDs.

### `getMintedPostIdsLength()`

```solidity
function getMintedPostIdsLength(address _user) external view returns (uint256)
```

This external view function returns the length of the minted post IDs array for a specific user. It takes the user's address as a parameter and returns the number of minted post IDs as a `uint256`.

### `getWeiEarnedByAuthorPerPostId()`

```solidity
function getWeiEarnedByAuthorPerPostId(uint256 _postId) external view returns (uint256)
```

This external view function returns the total amount of wei earned by the author for a specific post ID. It takes the post ID as a parameter and returns the amount of wei earned as a `uint256`.

### `addMintedPostId()`

```solidity
function addMintedPostId(address _user, uint256 _postId) external
```

This external function allows the post minter contract to add a minted post ID to the `getMintedPostIds` mapping for a specific user. It takes the user's address and the minted post ID as parameters.

### `addMintedWei()`

```solidity
function addMintedWei(address _user, uint256 _wei) external
```

This external function allows the post minter contract to add the amount of wei paid for minting posts by a specific user to the `getMintedWei` mapping. It takes the user's address and the amount of wei as parameters.

### `addWeiEarnedByAuthorPerPostId()`

```solidity
function addWeiEarnedByAuthorPerPostId(uint256 _postId, uint256 _wei) external
```

This external function allows the post minter contract to add the amount of wei earned by the author for a specific post ID to the `weiEarnedByAuthorPerPostId` mapping. It takes the post ID and the amount of wei earned as parameters.

## Owner-Only Functions

The following function can only be called by the contract owner.

### `setMinterAddress()`

```solidity
function setMinterAddress(address _minterAddress) external onlyOwner
```

This external function allows the contract owner to set the minter address. It takes the new minter address as a parameter and updates the `minterAddress` variable accordingly. It also emits the `MinterAddressChanged` event.
