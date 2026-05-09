# CheckBalance.sol
CheckBalance.sol
pragma solidity ^0.8.20;
contract CheckBalance {
    function get(address addr) public view returns(uint) {
        return addr.balance;
    }
}
