# Codyfight Token $CTOK - Contract Documentation

## Context Contract

Context provides information about the transaction sender.

_Context library from OpenZeppelin contracts._

### \_msgSender

```solidity
function _msgSender() internal view virtual returns (address)
```

_Returns the transaction sender address._

#### Return Values

| Name | Type    | Description                              |
| ---- | ------- | ---------------------------------------- |
| [0]  | address | sender\_ The transaction sender address. |

### \_msgData

```solidity
function _msgData() internal view virtual returns (bytes)
```

_Returns the transaction data._

#### Return Values

| Name | Type  | Description                  |
| ---- | ----- | ---------------------------- |
| [0]  | bytes | data\_ The transaction data. |

## ILssController

LssController is a contract that implements the lossless feature. It is used to control the lossless feature of the LERC20Burnable contract.
The LssController contract must implement the beforeTransfer, beforeTransferFrom, beforeApprove, beforeIncreaseAllowance, beforeDecreaseAllowance, and beforeBurn functions.
The LssController contract must be set in the LERC20Burnable contract.

_Interface of the LssController._

### beforeTransfer

```solidity
function beforeTransfer(address sender, address recipient, uint256 amount) external
```

_Function to be called before a transfer._

#### Parameters

| Name      | Type    | Description            |
| --------- | ------- | ---------------------- |
| sender    | address | The sender address.    |
| recipient | address | The recipient address. |
| amount    | uint256 | The transfer amount.   |

### beforeTransferFrom

```solidity
function beforeTransferFrom(address msgSender, address sender, address recipient, uint256 amount) external
```

_Function to be called before a transfer from._

#### Parameters

| Name      | Type    | Description                     |
| --------- | ------- | ------------------------------- |
| msgSender | address | The transaction sender address. |
| sender    | address | The sender address.             |
| recipient | address | The recipient address.          |
| amount    | uint256 | The transfer amount.            |

### beforeApprove

```solidity
function beforeApprove(address sender, address spender, uint256 amount) external
```

_Function to be called before an approve._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| sender  | address | The sender address.  |
| spender | address | The spender address. |
| amount  | uint256 | The approve amount.  |

### beforeIncreaseAllowance

```solidity
function beforeIncreaseAllowance(address msgSender, address spender, uint256 addedValue) external
```

_Function to be called before an increase allowance._

#### Parameters

| Name       | Type    | Description                     |
| ---------- | ------- | ------------------------------- |
| msgSender  | address | The transaction sender address. |
| spender    | address | The spender address.            |
| addedValue | uint256 | The added allowance amount.     |

### beforeDecreaseAllowance

```solidity
function beforeDecreaseAllowance(address msgSender, address spender, uint256 subtractedValue) external
```

_Function to be called before a decrease allowance._

#### Parameters

| Name            | Type    | Description                      |
| --------------- | ------- | -------------------------------- |
| msgSender       | address | The transaction sender address.  |
| spender         | address | The spender address.             |
| subtractedValue | uint256 | The subtracted allowance amount. |

### beforeBurn

```solidity
function beforeBurn(address account, uint256 amount) external
```

_Function to be called before a burn._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| account | address | The account address. |
| amount  | uint256 | The burn amount.     |

## LERC20Burnable Contract

LERC20Burnable is a contract that implements the ERC20 standard with burn and lossless features.
The LERC20Burnable contract is based on the OpenZeppelin Context contract.

_LERC20Burnable contract from Lossless.io. Extends the Context contract._

### recoveryAdmin

```solidity
address recoveryAdmin
```

recoveryAdmin is the address of the recovery admin, who can change the admin and turn off the lossless feature.

_Recovery admin variable._

### admin

```solidity
address admin
```

admin is the address of the admin, who will hold the minted tokens and have governance rights.

_Admin variable._

### timelockPeriod

```solidity
uint256 timelockPeriod
```

timelockPeriod is the period in seconds that the recovery admin must wait to turn off the lossless feature.

_Timelock period variable._

### losslessTurnOffTimestamp

```solidity
uint256 losslessTurnOffTimestamp
```

losslessTurnOffTimestamp is the timestamp when the lossless feature will be turned off.

_Lossless turn off timestamp variable._

### isLosslessOn

```solidity
bool isLosslessOn
```

isLosslessOn is a boolean that indicates if the lossless feature is on.

_Lossless on variable._

### lossless

```solidity
contract ILssController lossless
```

lossless is the address of the LssController contract, which implements the lossless feature.

_Lossless controller variable._

### constructor

```solidity
constructor(uint256 totalSupply_, string name_, string symbol_, address admin_, address recoveryAdmin_, uint256 timelockPeriod_, address lossless_) public
```

Constructor sets the initial values of the contract. It mints the total supply to the admin address.

_Constructor function._

#### Parameters

| Name             | Type    | Description                                |
| ---------------- | ------- | ------------------------------------------ |
| totalSupply\_    | uint256 | The total supply of the token.             |
| name\_           | string  | The name of the token.                     |
| symbol\_         | string  | The symbol of the token.                   |
| admin\_          | address | The address of the admin.                  |
| recoveryAdmin\_  | address | The address of the recovery admin.         |
| timelockPeriod\_ | uint256 | The timelock period in seconds.            |
| lossless\_       | address | The address of the LssController contract. |

### Transfer

```solidity
event Transfer(address _from, address _to, uint256 _value)
```

_Transfer event._

#### Parameters

| Name    | Type    | Description            |
| ------- | ------- | ---------------------- |
| \_from  | address | The sender address.    |
| \_to    | address | The recipient address. |
| \_value | uint256 | The transfer amount.   |

### Approval

```solidity
event Approval(address _owner, address _spender, uint256 _value)
```

_Approval event._

#### Parameters

| Name      | Type    | Description          |
| --------- | ------- | -------------------- |
| \_owner   | address | The owner address.   |
| \_spender | address | The spender address. |
| \_value   | uint256 | The approve amount.  |

### NewAdmin

```solidity
event NewAdmin(address _newAdmin)
```

_New admin event._

#### Parameters

| Name       | Type    | Description            |
| ---------- | ------- | ---------------------- |
| \_newAdmin | address | The new admin address. |

### NewRecoveryAdminProposal

```solidity
event NewRecoveryAdminProposal(address _candidate)
```

_New recovery admin proposal event._

#### Parameters

| Name        | Type    | Description            |
| ----------- | ------- | ---------------------- |
| \_candidate | address | The candidate address. |

### NewRecoveryAdmin

```solidity
event NewRecoveryAdmin(address _newAdmin)
```

_New recovery admin event._

#### Parameters

| Name       | Type    | Description                     |
| ---------- | ------- | ------------------------------- |
| \_newAdmin | address | The new recovery admin address. |

### LosslessTurnOffProposal

```solidity
event LosslessTurnOffProposal(uint256 _turnOffDate)
```

_Lossless turn off proposal event._

#### Parameters

| Name          | Type    | Description                  |
| ------------- | ------- | ---------------------------- |
| \_turnOffDate | uint256 | The turn off date timestamp. |

### LosslessOff

```solidity
event LosslessOff()
```

_Lossless off event._

### LosslessOn

```solidity
event LosslessOn()
```

_Lossless on event._

### lssAprove

```solidity
modifier lssAprove(address spender, uint256 amount)
```

The lssAprove modifier calls the beforeApprove function of the lossless contract.

_Lossless approve modifier._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| spender | address | The spender address. |
| amount  | uint256 | The approve amount.  |

### lssTransfer

```solidity
modifier lssTransfer(address recipient, uint256 amount)
```

The lssTransfer modifier calls the beforeTransfer function of the lossless contract.

_Lossless transfer modifier._

#### Parameters

| Name      | Type    | Description            |
| --------- | ------- | ---------------------- |
| recipient | address | The recipient address. |
| amount    | uint256 | The transfer amount.   |

### lssTransferFrom

```solidity
modifier lssTransferFrom(address sender, address recipient, uint256 amount)
```

The lssTransferFrom modifier calls the beforeTransferFrom function of the lossless contract.

_Lossless transfer from modifier._

#### Parameters

| Name      | Type    | Description            |
| --------- | ------- | ---------------------- |
| sender    | address | The sender address.    |
| recipient | address | The recipient address. |
| amount    | uint256 | The transfer amount.   |

### lssBurn

```solidity
modifier lssBurn(address account, uint256 amount)
```

The lssBurn modifier calls the beforeBurn function of the lossless contract.

_Lossless burn modifier._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| account | address | The account address. |
| amount  | uint256 | The burn amount.     |

### lssIncreaseAllowance

```solidity
modifier lssIncreaseAllowance(address spender, uint256 addedValue)
```

The lssIncreaseAllowance modifier calls the beforeIncreaseAllowance function of the lossless contract.

_Lossless increase allowance modifier._

#### Parameters

| Name       | Type    | Description                 |
| ---------- | ------- | --------------------------- |
| spender    | address | The spender address.        |
| addedValue | uint256 | The added allowance amount. |

### lssDecreaseAllowance

```solidity
modifier lssDecreaseAllowance(address spender, uint256 subtractedValue)
```

The lssDecreaseAllowance modifier calls the beforeDecreaseAllowance function of the lossless contract.

_Lossless decrease allowance modifier._

#### Parameters

| Name            | Type    | Description                      |
| --------------- | ------- | -------------------------------- |
| spender         | address | The spender address.             |
| subtractedValue | uint256 | The subtracted allowance amount. |

### onlyRecoveryAdmin

```solidity
modifier onlyRecoveryAdmin()
```

The onlyRecoveryAdmin modifier restricts access to the recovery admin.

_Recovery admin modifier._

### transferOutBlacklistedFunds

```solidity
function transferOutBlacklistedFunds(address[] from) external
```

This function allows the lossless contract to transfer out blacklisted funds.

_Function to transfer out blacklisted funds._

#### Parameters

| Name | Type      | Description                                                      |
| ---- | --------- | ---------------------------------------------------------------- |
| from | address[] | The array of addresses from which the funds will be transferred. |

### setLosslessAdmin

```solidity
function setLosslessAdmin(address newAdmin) external
```

This function allows the recovery admin to set a new admin.

_Function to set new admin._

#### Parameters

| Name     | Type    | Description            |
| -------- | ------- | ---------------------- |
| newAdmin | address | The new admin address. |

### transferRecoveryAdminOwnership

```solidity
function transferRecoveryAdminOwnership(address candidate, bytes32 keyHash) external
```

This function allows the recovery admin to transfer the recovery admin ownership to a candidate address.

_Function to transfer recovery admin ownership._

#### Parameters

| Name      | Type    | Description            |
| --------- | ------- | ---------------------- |
| candidate | address | The candidate address. |
| keyHash   | bytes32 | The key hash.          |

### acceptRecoveryAdminOwnership

```solidity
function acceptRecoveryAdminOwnership(bytes key) external
```

This function allows the candidate address to accept the recovery admin ownership.

_Function to accept recovery admin ownership._

#### Parameters

| Name | Type  | Description |
| ---- | ----- | ----------- |
| key  | bytes | The key.    |

### proposeLosslessTurnOff

```solidity
function proposeLosslessTurnOff() external
```

This function allows the recovery admin to propose to turn off the lossless features.

_Function to propose lossless turn off._

### executeLosslessTurnOff

```solidity
function executeLosslessTurnOff() external
```

This function allows the recovery admin to execute the lossless turn off, when the timelock period has passed.

_Function to execute lossless turn off._

### executeLosslessTurnOn

```solidity
function executeLosslessTurnOn() external
```

This function allows the recovery admin to execute the lossless turn on.

_Function to execute lossless turn on._

### getAdmin

```solidity
function getAdmin() public view virtual returns (address)
```

_Function to get the admin address._

#### Return Values

| Name | Type    | Description        |
| ---- | ------- | ------------------ |
| [0]  | address | The admin address. |

### name

```solidity
function name() public view virtual returns (string)
```

_Function to get the name of the token._

#### Return Values

| Name | Type   | Description            |
| ---- | ------ | ---------------------- |
| [0]  | string | The name of the token. |

### symbol

```solidity
function symbol() public view virtual returns (string)
```

_Function to get the symbol of the token._

#### Return Values

| Name | Type   | Description              |
| ---- | ------ | ------------------------ |
| [0]  | string | The symbol of the token. |

### decimals

```solidity
function decimals() public view virtual returns (uint8)
```

_Function to get the decimals of the token._

#### Return Values

| Name | Type  | Description                |
| ---- | ----- | -------------------------- |
| [0]  | uint8 | The decimals of the token. |

### totalSupply

```solidity
function totalSupply() public view virtual returns (uint256)
```

_Function to get the total supply of the token._

#### Return Values

| Name | Type    | Description                    |
| ---- | ------- | ------------------------------ |
| [0]  | uint256 | The total supply of the token. |

### balanceOf

```solidity
function balanceOf(address account) public view virtual returns (uint256)
```

_Function to get the balance of an account._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| account | address | The account address. |

#### Return Values

| Name | Type    | Description                 |
| ---- | ------- | --------------------------- |
| [0]  | uint256 | The balance of the account. |

### transfer

```solidity
function transfer(address recipient, uint256 amount) public virtual returns (bool)
```

_Function to transfer tokens. Uses the lssTransfer modifier to call the beforeTransfer function of the lossless contract._

#### Parameters

| Name      | Type    | Description            |
| --------- | ------- | ---------------------- |
| recipient | address | The recipient address. |
| amount    | uint256 | The transfer amount.   |

#### Return Values

| Name | Type | Description                                               |
| ---- | ---- | --------------------------------------------------------- |
| [0]  | bool | A boolean that indicates if the operation was successful. |

### allowance

```solidity
function allowance(address owner, address spender) public view virtual returns (uint256)
```

_Function to get the allowance of a spender on an owner's tokens._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| owner   | address | The owner address.   |
| spender | address | The spender address. |

#### Return Values

| Name | Type    | Description                                         |
| ---- | ------- | --------------------------------------------------- |
| [0]  | uint256 | The allowance of the spender on the owner's tokens. |

### approve

```solidity
function approve(address spender, uint256 amount) public virtual returns (bool)
```

_Function to approve a spender to spend an amount of tokens. Uses the lssAprove modifier to call the beforeApprove function of the lossless contract._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| spender | address | The spender address. |
| amount  | uint256 | The approve amount.  |

#### Return Values

| Name | Type | Description                                               |
| ---- | ---- | --------------------------------------------------------- |
| [0]  | bool | A boolean that indicates if the operation was successful. |

### transferFrom

```solidity
function transferFrom(address sender, address recipient, uint256 amount) public virtual returns (bool)
```

_Function to transfer tokens from an owner to a recipient. Uses the lssTransferFrom modifier to call the beforeTransferFrom function of the lossless contract._

#### Parameters

| Name      | Type    | Description            |
| --------- | ------- | ---------------------- |
| sender    | address | The sender address.    |
| recipient | address | The recipient address. |
| amount    | uint256 | The transfer amount.   |

#### Return Values

| Name | Type | Description                                               |
| ---- | ---- | --------------------------------------------------------- |
| [0]  | bool | A boolean that indicates if the operation was successful. |

### increaseAllowance

```solidity
function increaseAllowance(address spender, uint256 addedValue) public virtual returns (bool)
```

_Function to increase the allowance of a spender. Uses the lssIncreaseAllowance modifier to call the beforeIncreaseAllowance function of the lossless contract._

#### Parameters

| Name       | Type    | Description                 |
| ---------- | ------- | --------------------------- |
| spender    | address | The spender address.        |
| addedValue | uint256 | The added allowance amount. |

#### Return Values

| Name | Type | Description                                               |
| ---- | ---- | --------------------------------------------------------- |
| [0]  | bool | A boolean that indicates if the operation was successful. |

### decreaseAllowance

```solidity
function decreaseAllowance(address spender, uint256 subtractedValue) public virtual returns (bool)
```

_Function to decrease the allowance of a spender. Uses the lssDecreaseAllowance modifier to call the beforeDecreaseAllowance function of the lossless contract._

#### Parameters

| Name            | Type    | Description                      |
| --------------- | ------- | -------------------------------- |
| spender         | address | The spender address.             |
| subtractedValue | uint256 | The subtracted allowance amount. |

#### Return Values

| Name | Type | Description                                               |
| ---- | ---- | --------------------------------------------------------- |
| [0]  | bool | A boolean that indicates if the operation was successful. |

### \_transfer

```solidity
function _transfer(address sender, address recipient, uint256 amount) internal virtual
```

_Internal function to transfer tokens. Overrides the \_transfer function of the Context contract to enforce specific conditions._

#### Parameters

| Name      | Type    | Description            |
| --------- | ------- | ---------------------- |
| sender    | address | The sender address.    |
| recipient | address | The recipient address. |
| amount    | uint256 | The transfer amount.   |

### \_mint

```solidity
function _mint(address account, uint256 amount) internal virtual
```

Mint function is only executed at contract deployment. No mint function is available after deployment.

_Internal function to mint tokens. Overrides the \_mint function of the Context contract to enforce specific conditions._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| account | address | The account address. |
| amount  | uint256 | The mint amount.     |

### \_burn

```solidity
function _burn(address account, uint256 amount) internal virtual
```

_Internal function to burn tokens. Overrides the \_burn function of the Context contract to enforce specific conditions._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| account | address | The account address. |
| amount  | uint256 | The burn amount.     |

### \_approve

```solidity
function _approve(address owner, address spender, uint256 amount) internal virtual
```

_Internal function to approve a spender to spend an amount of tokens._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| owner   | address | The owner address.   |
| spender | address | The spender address. |
| amount  | uint256 | The approve amount.  |

### burn

```solidity
function burn(uint256 amount) public virtual
```

Burn function may not be allowed if the lossless feature is on, Lossless controller may block the burn.

_Function to burn tokens. Uses the lssBurn modifier to call the beforeBurn function of the lossless contract._

#### Parameters

| Name   | Type    | Description      |
| ------ | ------- | ---------------- |
| amount | uint256 | The burn amount. |

### burnFrom

```solidity
function burnFrom(address account, uint256 amount) public virtual
```

Burn function may not be allowed if the lossless feature is on, Lossless controller may block the burn.

_Function to burn tokens from an account. Uses the lssBurn modifier to call the beforeBurn function of the lossless contract._

#### Parameters

| Name    | Type    | Description          |
| ------- | ------- | -------------------- |
| account | address | The account address. |
| amount  | uint256 | The burn amount.     |

## CodyfightToken Contract

CodyfightToken is the official token of Codyfight. Tokens are only minted at contract deployment. No mint function is available after deployment. Tokens can be burned.

_CodyfightToken fully inherits the LERC20Burnable contract, which implements the ERC20 standard with burn and lossless features._

### constructor

```solidity
constructor(uint256 totalSupply_, string name_, string symbol_, address admin_, address recoveryAdmin_, uint256 timelockPeriod_, address lossless_) public
```

Constructor sets the initial values of the contract. It mints the total supply to the admin address.

_Constructor function._

#### Parameters

| Name             | Type    | Description                                |
| ---------------- | ------- | ------------------------------------------ |
| totalSupply\_    | uint256 | The total supply of the token.             |
| name\_           | string  | The name of the token.                     |
| symbol\_         | string  | The symbol of the token.                   |
| admin\_          | address | The address of the admin.                  |
| recoveryAdmin\_  | address | The address of the recovery admin.         |
| timelockPeriod\_ | uint256 | The timelock period in seconds.            |
| lossless\_       | address | The address of the LssController contract. |
