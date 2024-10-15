## CodyfightGaz

This contract allows minting and burning but disables transfers and approvals. Only the owner can mint new tokens.

_CGAZ is a utility token that follows the ERC20 standard from OpenZeppelin._

### constructor

```solidity
constructor(address owner) public
```

Constructor initializes the token name and symbol, and sets the owner.

_Constructor function._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| owner | address | The address to be set as the owner of the contract. |

### mint

```solidity
function mint(address to, uint256 amount) public
```

This function allows the owner to mint tokens to a specific address.

_Function to mint new tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| to | address | The address that will receive the newly minted tokens. |
| amount | uint256 | The amount of tokens to be minted. |

### batchMint

```solidity
function batchMint(address[] to, uint256[] amount) external
```

This function allows the owner to mint tokens to multiple addresses.

_Function to batch mint new tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| to | address[] | An array of addresses that will receive the newly minted tokens. |
| amount | uint256[] | An array of amounts of tokens to be minted. |

### burnFrom

```solidity
function burnFrom(address from, uint256 amount) public
```

This function allows the owner to spend tokens from a specific address.
This skip the need for the user to deal with gas costs.

_Function to spend tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| from | address | The address to burn tokens from. |
| amount | uint256 | The amount of tokens to be burned. |

### burn

```solidity
function burn(uint256 amount) external
```

This function allows any token holder to burn their own tokens.

_Function to burn tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| amount | uint256 | The amount of tokens to be burned. |

### deposit

```solidity
function deposit(address from, address to, uint256 amount) external
```

This function allows the owner to deposit tokens from one address to another.
This skip the need for the user to deal with gas costs.

_Function to deposit tokens._

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| from | address | The address to burn tokens from. |
| to | address | The address to mint tokens to. |
| amount | uint256 | The amount of tokens to be transferred. |

### _transfer

```solidity
function _transfer(address, address, uint256) internal pure
```

This function is overridden to disable all token transfers.
This function will always revert, effectively disabling transfers.

_Internal function to transfer tokens._

### transferFrom

```solidity
function transferFrom(address, address, uint256) public pure returns (bool)
```

This function will always revert, effectively disabling transfers via transferFrom.

_Override transferFrom to disable transfers via transferFrom._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | bool | Always reverts with "CGAZ: transfers are disabled". |

### _approve

```solidity
function _approve(address, address, uint256) internal pure
```

This function is overridden to disable approvals.
This function will always revert, effectively disabling approvals.

_Internal function to approve spending of tokens._

### allowance

```solidity
function allowance(address, address) public pure returns (uint256)
```

This function will always revert, effectively disabling allowance checks.

_Override allowance function to disable checking allowances._

#### Return Values

| Name | Type | Description |
| ---- | ---- | ----------- |
| [0] | uint256 | Always reverts with "CGAZ: approvals are disabled". |
